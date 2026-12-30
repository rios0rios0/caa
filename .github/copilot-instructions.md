# Copilot Instructions for CAA

## Project Overview

**CAA (Classic Academic Algorithms)** is a Java 8 Maven project that implements four classic sorting algorithms with a built-in instruction-counting benchmarking framework. It measures best-case, worst-case, and average-case performance across varying input sizes by counting the exact number of primitive operations (comparisons, swaps, assignments) executed during sorting.

## Repository Structure

```
caa/
├── .changes/
│   └── unreleased/               # chlog fragments (CHANGELOG.md is generated from these)
├── .github/
│   ├── CODEOWNERS                # @rios0rios0 owns every path (code-owner review required)
│   ├── copilot-instructions.md
│   ├── skills/
│   │   └── code-review/SKILL.md  # repo-tailored code-review skill
│   └── workflows/
│       ├── default.yaml          # CI pipeline (delegates to shared maven-library workflow)
│       ├── claude-review.yaml    # automated Claude code review (reusable workflow caller)
│       └── claude-mention.yaml   # @claude mention responder (reusable workflow caller)
├── src/
│   └── main/
│       ├── java/
│       │   └── com/rios0rios0/
│       │       ├── Main.java                        # Entry point – runs demos and analysis for all 4 algorithms
│       │       ├── ordination/
│       │       │   ├── Sort.java                    # Interface: int[] sort(int[])
│       │       │   ├── DefaultSort.java             # Abstract base – instruction counter, demo(), analysis()
│       │       │   ├── HeapSort.java                # Max-heap sort with recursive heapify
│       │       │   ├── InsertionSort.java           # Insertion sort with element shifting
│       │       │   ├── QuickSort.java               # Recursive quicksort with first-element pivot
│       │       │   └── RadixSort.java               # LSD radix sort with counting sort subroutine
│       │       └── utils/
│       │           ├── Array.java                   # Random array generation and printing
│       │           ├── Colorize.java                # ANSI escape code formatting
│       │           └── Console.java                 # Colored console output helpers
│       └── resources/
│           └── META-INF/
│               └── MANIFEST.MF                      # JAR manifest
├── pom.xml                                          # Maven build configuration
├── .gitleaksignore
├── AGENTS.md                                        # shared agent instructions
├── CHANGELOG.md
├── CLAUDE.md                                        # imports AGENTS.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Technology Stack

| Component    | Details                                                     |
|--------------|-------------------------------------------------------------|
| **Language** | Java 8 (lambdas, streams, `OptionalInt`)                   |
| **Build**    | Apache Maven 3 with `maven-assembly-plugin`                 |
| **CI**       | GitHub Actions via `rios0rios0/pipelines` shared workflow   |
| **Output**   | ANSI terminal colors via escape sequences (`Colorize`)      |

## Build, Test, and Run Commands

### Build

```bash
mvn clean package
# Produces: target/CAA-X.Y.Z-jar-with-dependencies.jar (X.Y.Z is the pom.xml <version>)
# Typical duration: ~10–15 seconds
```

### Run

```bash
# Run via Maven exec plugin
mvn exec:java -Dexec.mainClass="com.rios0rios0.Main"

# Run via assembled JAR
java -jar target/CAA-X.Y.Z-jar-with-dependencies.jar
```

### Test

```bash
mvn test
```

### Clean

```bash
mvn clean
```

## Architecture and Design Patterns

### Class Hierarchy

```
Sort (interface)
  └── DefaultSort (abstract)
        ├── HeapSort
        ├── InsertionSort
        ├── QuickSort
        └── RadixSort
```

- **`Sort` interface** – defines `int[] sort(int[])` as the contract for all sorting implementations.
- **`DefaultSort` abstract class** – provides the benchmarking infrastructure shared by all algorithms:
  - `instructions` counter with `inc(n)` to accumulate operations and `setInstructions(0)` to reset.
  - `demo(bestCase, worstCase)` – runs best/worst case inputs, prints results, then runs scaling tests from 625 to 20 000 elements (doubling each step).
  - `analysis(times)` – runs `times` (default 50) iterations across 6 array sizes (5, 10, 50, 100, 1 000, 10 000), and prints the mean instruction count per size (the sum in `performance` divided by `times`; the printed label says "Median").
  - `performance` map (`LinkedHashMap<Integer, Float>`) accumulates instruction counts per array size across iterations.
- Each algorithm overrides `sort(int[])`, resets with `setInstructions(0)`, and calls `inc(n)` inside every primitive operation to count instructions. Sorts are in place: they mutate and return the input array.

### Utilities

- **`Array`** – generates random integer arrays with values in `[0, size*10)` using `java.util.Random` and `OptionalInt` streams.
- **`Colorize`** – builds ANSI escape sequences supporting bold, italic, underline, and the colors in `Colorize.Params` (`Console` uses green, red, blue, brown, and gray).
- **`Console`** – provides `showMsgSuccess()`, `showMsgError()`, and `showMsgInfo()` wrappers (plus `showSyn()`, `showAck()`, and plain `showMsg()`) that print colorized messages to stdout.

## Sorting Algorithms

| Algorithm      | Best Case   | Worst Case   | Average Case | Key Detail                                  |
|----------------|-------------|--------------|--------------|---------------------------------------------|
| HeapSort       | O(n log n)  | O(n log n)   | O(n log n)   | Max-heap; recursive `heapify`              |
| InsertionSort  | O(n)        | O(n²)        | O(n²)        | Shift-based; inner loop counts operations  |
| QuickSort      | O(n log n)  | O(n²)        | O(n log n)   | First-element pivot; Hoare-style partition  |
| RadixSort      | O(d·n)      | O(d·n)       | O(d·n)       | LSD digit-by-digit counting sort           |

## CI/CD Pipeline

The workflow in `.github/workflows/default.yaml` delegates to the shared reusable pipeline:

```
rios0rios0/pipelines/.github/workflows/maven-library.yaml@main
```

It triggers on:
- Pushes to `main`
- Any tag push
- Pull requests targeting `main`
- Manual dispatch (`workflow_dispatch`)

Required permissions: `security-events: write`, `contents: write`.

## Development Workflow

1. Fork and clone the repository.
2. Create a feature branch: `git checkout -b feat/my-change`
3. Make changes following the conventions below.
4. Build and verify: `mvn clean package`
5. Run the application to manually verify output: `mvn exec:java -Dexec.mainClass="com.rios0rios0.Main"`
6. Run tests: `mvn test`
7. Commit following the [commit conventions](https://github.com/rios0rios0/guide/wiki/Git-Flow) (Conventional Commits).
8. Open a pull request against `main`.

## Coding Conventions

- **Java 8 only** – use lambdas, streams, and `Optional`/`OptionalInt` where appropriate; avoid features from later Java versions.
- **Instruction counting** – every new sorting algorithm must reset with `setInstructions(0)` at the start of `sort` and call `inc(n)` inside each primitive operation (comparisons, swaps, assignments) to maintain accurate benchmarking.
- **`Sort` interface** – all sorting implementations must implement `Sort` and extend `DefaultSort`.
- **Naming** – class names use PascalCase; method and variable names use camelCase.
- **Output** – use `Console.showMsgSuccess()`, `Console.showMsgInfo()`, and `Console.showMsgError()` for colored output; do not use raw `System.out.println` in algorithm or demo code.
- **Package structure** – algorithm classes belong in `com.rios0rios0.ordination`; utility classes belong in `com.rios0rios0.utils`.
- **No external dependencies** – the project has no runtime dependencies beyond the JDK; keep it dependency-free.

## Common Tasks

### Adding a new sorting algorithm

1. Create a new class in `src/main/java/com/rios0rios0/ordination/` extending `DefaultSort` and implementing `Sort`.
2. Override `sort(int[])`, reset with `setInstructions(0)`, and call `inc(n)` inside every primitive operation.
3. Define meaningful best-case and worst-case input arrays.
4. Register the algorithm in `Main.java` alongside the existing four.

### Updating the version

Update the `<version>` tag in `pom.xml`; the docs use the version-agnostic `CAA-X.Y.Z` JAR name and need no change.

## Troubleshooting

- **`ClassNotFoundException` when running the JAR** – ensure you used `mvn clean package` (not just `mvn compile`) so the assembly plugin produces the fat JAR with the correct manifest.
- **ANSI colors not rendered** – the terminal must support ANSI escape codes. On Windows, use Windows Terminal or enable virtual terminal processing.
- **`mvn exec:java` not found** – the `exec-maven-plugin` is not declared in `pom.xml`; use the JAR approach instead, or add the plugin explicitly.

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
