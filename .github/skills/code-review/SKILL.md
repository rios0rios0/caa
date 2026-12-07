---
name: code-review
description: "Review pull requests and diffs in caa — the Classic Academic Algorithms collection in Java — against the rios0rios0/guide standards, with extra weight on the `Sort` contract, the instruction-counting benchmark, and algorithmic correctness. Use when reviewing a PR, a branch, or staged changes here."
---

# Code review — `caa`

`caa` implements four classic sorting algorithms (heap, insertion, quick, radix) behind one `Sort` interface, with a shared `DefaultSort` base that counts instructions and runs scaling analyses. It is teaching code: clarity and measurable complexity matter more than raw speed.

## When to use this skill

Use it whenever you are asked to review a pull request, a diff, a branch, or staged changes
in this repository — and before opening a pull request of your own, as a self-check. It is a
**review** skill: it produces findings, not commits.

## Source of truth

The canonical engineering standards live in the
**[rios0rios0/guide wiki](https://github.com/rios0rios0/guide/wiki)**. This file is a
repo-tailored index into that guide plus the rules that only apply here. Precedence, highest
first:

1. This repository's `AGENTS.md`, `.github/copilot-instructions.md`, and `CONTRIBUTING.md` —
   they describe *this* codebase and its load-bearing invariants.
2. The **rios0rios0/guide** wiki — the shared standard.
3. General language idiom.

When the guide and a general convention disagree, the guide wins. When this file and the
guide disagree, the guide wins and this file should be corrected in the same pull request.

### Guide pages that apply here

| Topic | Page |
|-------|------|
| Java — overview, Liquibase, design principles | [Java](https://github.com/rios0rios0/guide/wiki/Java) |
| Java Conventions — `<Operation><Entity>` naming, entities, mappers | [Java-Conventions](https://github.com/rios0rios0/guide/wiki/Java-Conventions) |
| Java Formatting and Linting — Spotless, Checkstyle, PMD, SpotBugs | [Java-Formatting-and-Linting](https://github.com/rios0rios0/guide/wiki/Java-Formatting-and-Linting) |
| Java Type System — records, generics, sealed classes | [Java-Type-System](https://github.com/rios0rios0/guide/wiki/Java-Type-System) |
| Java Logging — SLF4J with `{}` placeholders | [Java-Logging](https://github.com/rios0rios0/guide/wiki/Java-Logging) |
| Java Testing — JUnit 5, BDD blocks | [Java-Testing](https://github.com/rios0rios0/guide/wiki/Java-Testing) |
| Java Project Structure | [Java-Project-Structure](https://github.com/rios0rios0/guide/wiki/Java-Project-Structure) |
| YAML Conventions — `.yaml`, single quotes, unquoted scalars | [YAML](https://github.com/rios0rios0/guide/wiki/YAML) |
| Architecture — Clean Architecture and SOLID | [Architecture](https://github.com/rios0rios0/guide/wiki/Architecture) |
| Tests — BDD structure, description patterns, test doubles | [Tests](https://github.com/rios0rios0/guide/wiki/Tests) |
| Mapper Design Pattern — replacing `switch`/`case` | [Mapper-Design-Pattern](https://github.com/rios0rios0/guide/wiki/Mapper-Design-Pattern) |
| Git Flow — branches, commits, SemVer, breaking changes | [Git-Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) |
| Documentation & Change Control — changelog and docs discipline | [Documentation-&-Change-Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) |
| CHANGELOG Formatting — capitalisation and backticks | [CHANGELOG-Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting) |
| Security — OWASP checklist, secret hygiene, SAST | [Security](https://github.com/rios0rios0/guide/wiki/Security) |
| CI & CD — pipeline stages and the local quality gates | [CI-&-CD](https://github.com/rios0rios0/guide/wiki/CI-&-CD) |
| Code Style — baseline naming and the operations vocabulary | [Code-Style](https://github.com/rios0rios0/guide/wiki/Code-Style) |

## How to run the review

1. **Establish the range.** Resolve the default branch with
   `git symbolic-ref refs/remotes/origin/HEAD` (strip `refs/remotes/origin/`; fall back to `main`),
   then read the diff with `git diff <default>...HEAD` and the file list with
   `git diff <default>...HEAD --name-only`.
2. **Read whole files, not just hunks.** A hunk cannot show a layering violation, a missing
   test, or a duplicated helper. Open every changed file in full, plus the files it imports
   from the layer below.
3. **Check the change set as a unit** — not only the code. A change that alters behaviour,
   configuration, or architecture is incomplete without its changelog entry and its
   documentation update, and that omission is a finding in its own right.
4. **Map every finding to a rule.** Each finding must name the rule it breaks and link the
   guide page (or the repository file) that states it. A comment that cannot be traced to a
   rule is a suggestion, not a defect — label it as such.
5. **Report, do not rewrite.** Produce the review in the output format below. Only edit files
   when the request explicitly asks for fixes.

## What matters most in `caa`

These are the checks that catch real defects in this repository. Work through
them before the generic ones.

- **`Sort` is the contract**: `int[] sort(int[])`. A new algorithm implements it and extends `DefaultSort`; it does not add a parallel entry point or change the signature.
- **The instruction counter is the measurement.** `inc(n)` must be called on every counted operation and `setInstructions(0)` must reset between runs. An algorithm that forgets to count, or that counts inconsistently with its siblings, makes the whole comparison meaningless — **Critical** for this repository's purpose.
- **Sorts are in place:** every algorithm mutates and returns the caller's array, and `demo()`/`analysis()` rely on handing each `sort` call a fresh array. Flag a change that reuses one input array across counted runs, or a new algorithm that departs from the in-place contract without saying so.
- **Correctness needs the boundary cases**: empty array, single element, already sorted, reverse sorted, all-equal elements, and negative values (radix sort in particular). A new algorithm without them is incomplete.
- **Do not change the analysis parameters casually** — `analysis(times)` defaults to 50 iterations across sizes 5, 10, 50, 100, 1 000, 10 000, and `demo` scales from 625 to 20 000 by doubling. Published numbers stop being comparable if these move.
- Console output goes through `Console` (and `Array.printArray`), not raw `System.out` scattered through the algorithms; `Colorize.setColor` is package-private to `utils`.
- Recursive implementations (heapify, quicksort) need a stated depth bound or an argument for why the input size cannot overflow the stack.

### Commands a reviewer should be able to quote

```bash
mvn clean package      # target/CAA-<version>-jar-with-dependencies.jar
mvn test
mvn exec:java -Dexec.mainClass="com.rios0rios0.Main"
```

## Java conventions

See [Java Conventions](https://github.com/rios0rios0/guide/wiki/Java-Conventions), [Java Type System](https://github.com/rios0rios0/guide/wiki/Java-Type-System),
[Java Logging](https://github.com/rios0rios0/guide/wiki/Java-Logging), and
[Formatting and Linting](https://github.com/rios0rios0/guide/wiki/Java-Formatting-and-Linting).

- `PascalCase` for classes, `camelCase` for methods and fields; the `<Operation><Entity>`
  pattern for commands, controllers, services, repositories, and mappers.
- Entities stay framework-agnostic; persistence and transport annotations belong on the
  models and DTOs of the infrastructure layer.
- This project has no logging framework and no runtime dependencies (do not ask for SLF4J):
  output goes through `Console`, never raw `System.out.println` outside `utils` and never
  `printStackTrace()`.
- Prefer classes with `final` fields for immutable data (records need Java 16; this project
  is Java 8) and `Optional` over returning `null`; never use raw generic types or `Object` as
  a catch-all parameter.
- Catch the narrowest exception that can be thrown; an empty `catch` block, or one that only
  prints, is a finding.
- Formatting is Google Java Format via Spotless; Checkstyle and PMD findings are fixed, not
  suppressed without justification.

### Dispatch tables over `switch`

See [Mapper Design Pattern](https://github.com/rios0rios0/guide/wiki/Mapper-Design-Pattern). Two or three stable cases may stay a
`switch`. Four or more, or a set that grows with features, becomes a map from key to handler
so that adding a case is a new entry rather than an edit to the dispatcher. Flag new
`switch`/`if-else` chains that dispatch on a string or enum key.

### YAML

See [YAML Conventions](https://github.com/rios0rios0/guide/wiki/YAML). The extension is `.yaml`, never `.yml`. String values are
single-quoted; double quotes appear only where interpolation or an escape needs them;
booleans and numbers are never quoted. This applies to workflows, compose files, manifests,
and YAML blocks inside Markdown.

## Tests

See [Tests](https://github.com/rios0rios0/guide/wiki/Tests).

- There is no test suite under `src/test/` yet — a pull request that adds or changes an algorithm should start one, using JUnit 5 and the BDD blocks below.
- Assert on the sorted output *and* on the instruction count's growth shape; a sort that returns the right answer with quadratic counting is still wrong here.

### Rules that hold for every test in this repository

- **BDD blocks are mandatory.** Every test body carries `// given` / `// when` / `// then`
  (`# given` / `# when` / `# then` in Python) delimiting preconditions, the action, and the
  assertions. A test without them is a finding.
- **Descriptions follow the layer.** Commands: `"should call <listener> when …"`.
  Controllers: `"should respond <HTTP_STATUS> when …"`. Services and repositories:
  `"should … when …"`, with at least one success and one failure case per public method.
- **Mock libraries are banned** — the category, not just the names: `testify/mock`,
  `golang/mock`, `mockery`, `go-sqlmock`, `httpmock`, `gock`, Mockito, EasyMock, PowerMock,
  `unittest.mock`, `pytest-mock`, `responses`, `requests-mock`, `jest.mock()` module mocking,
  `sinon`, `nock`, `testdouble`. Doubles are hand-rolled: stubs return canned answers,
  in-memory implementations hold state, and a spy that records calls is used only when
  nothing observable exists. Reaching for a mock library almost always means a port is
  missing — extract the interface the consumer needs instead.
- **Driver-level and transport-level mocks are the worst case.** SQL and HTTP behaviour is
  proven against the real thing: a real database with the real migrations for stores, a real
  local test server for outbound clients. Those are not mocks; they are real implementations
  under test control.
- **Builders construct test data.** Complex entities and DTOs come from builders, not from
  long literal structs repeated across files.
- A test deleted, skipped, or weakened to make a change pass is a Critical finding.

## Documentation and change control

See [Documentation & Change Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) and
[CHANGELOG Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting).

This repository uses **chlog fragments**. `CHANGELOG.md` is generated and is never edited by
hand.

- Every change ships a fragment created with `chlog new --kind <Kind> --body '…'`, staged in
  the **same commit** as the code. Kinds: `Added`, `Changed`, `Deprecated`, `Removed`,
  `Fixed`, `Security`.
- A backward-incompatible change to the public interface additionally carries `--breaking`.
  The kind alone never triggers a major bump.
- A hand-edited `CHANGELOG.md`, or a code change with no fragment under
  `.changes/unreleased/`, is a **Critical** finding — `chlog check` fails the build for it.
- Fragment bodies start with a lowercase verb in simple past tense, capitalise proper nouns
  (GitHub, Go, Docker), and wrap code identifiers and versions in backticks.
- `README.md` is updated whenever usage, setup, configuration, or architecture changes;
  `.github/copilot-instructions.md` and `AGENTS.md` whenever the workflow, commands, or
  structure changes. Documentation and code ship in one commit.

## Git Flow and pull-request hygiene

See [Git Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) and [Merge Guide](https://github.com/rios0rios0/guide/wiki/Merge-Guide).

- Branch names are `feat/`, `fix/`, `refactor/`, `chore/`, `test/`, or `docs/` followed by a
  ticket ID or a short slug — `feat/TICKET-000`, `fix/input-mask`.
- Commit subjects are `type(SCOPE): message`: simple past tense (`added`, `fixed`, `changed`,
  `removed`), lowercase first word, no trailing period, code identifiers in backticks.
- Branches are synchronised with `git rebase`, never `git merge`. A merge commit from the
  default branch inside a feature branch is a finding.
- Breaking changes are flagged in **three** places: the commit footer
  (`**BREAKING CHANGE:** …`), the changelog, and the pull-request description. One or two of
  the three is not enough.
- Versions follow [SemVer](https://semver.org/): MAJOR for incompatible changes, MINOR for
  features, PATCH for fixes.

## Security

See [Security](https://github.com/rios0rios0/guide/wiki/Security).

- **No hard-coded secrets.** API keys, tokens, passwords, and private keys belong in
  environment variables or a secret manager — never in source, tests, fixtures, or the
  changelog. A secret that reaches a commit must be rotated, not merely deleted.
- **Never write a PEM header sentinel or a realistic key shape into a fixture** (GitHub,
  OpenAI, AWS, or Slack token prefixes, JWT-shaped strings, or the dashed `BEGIN …` banners).
  Gitleaks matches the shape, not the value, so a placeholder that merely *looks* like a
  credential fails the pipeline — spelling those prefixes out here would trip it too. Use
  inert placeholders such as `fixture-token-placeholder`.
- **Suppressions must be justified.** Entries in `.gitleaksignore`, `.trivyignore`,
  `.semgrepignore`, or `.codeql-false-positives` need a fingerprint, a dated comment, and a
  reason. A suppression added to silence a real finding is a Critical.
- Validate and sanitise every external input; use parameterised queries; apply least
  privilege; keep secrets out of logs.
- Dependency manifest changes are reviewed for new transitive vulnerabilities. When a fix
  exists, bump the version rather than suppressing the finding.

## What not to flag

A review that raises noise gets ignored. Do not report these:

- The absence of `make` targets — this project builds with Maven directly.
- Portuguese or academic naming in the demo output.
- Anything the guide does not require and this file does not list, unless it is a genuine correctness or security defect — say so plainly and label it a Suggestion.

## Review output format

```
## Code review: <branch or PR>

### Critical (must fix before merge)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule> (<guide page or repo file>)

### Warning (should fix)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule>

### Suggestion (optional)
- `path/to/file.ext:LINE` — <improvement>

### Change-control checklist
- [ ] Changelog entry present for every behavioural change
- [ ] `README.md` updated if usage, setup, or architecture changed
- [ ] `.github/copilot-instructions.md` and `AGENTS.md` updated if the workflow, commands, or structure changed
- [ ] Commit messages follow `type(SCOPE): message` in simple past tense
- [ ] Breaking changes flagged in the commit footer, the changelog, and the PR description

### Verdict: APPROVE / REQUEST CHANGES
<one paragraph: the blocking findings, or why the change is ready>
```

## Severity

| Severity       | Use for                                                                                                                            |
|----------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Critical**   | Broken dependency direction, a leaked secret, an injection or authentication flaw, a missing changelog entry, a banned mock library, a load-bearing invariant broken, a test deleted rather than fixed. |
| **Warning**    | Naming that departs from the guide, a missing test for a new branch of logic, an unexplained magic value, a stale README or instructions file, a `switch` that should be a map. |
| **Suggestion** | Readability, consistency with neighbouring modules, and performance ideas that no rule mandates.                                     |

Rank findings most severe first, and state plainly when nothing blocks the merge — an empty
Critical section is a valid, useful review.
