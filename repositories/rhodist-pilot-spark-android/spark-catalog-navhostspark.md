---
name: NavHostSpark
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/navigation/NavHost.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 64.95
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NavHostSpark

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavHostSpark
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["NavHostSpark"]{1.0000, 1.0000, 0.0714, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: navController, startDestination, navigationMode, modifier, contentAlignment, route. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NavHostSpark"] --> u0["ComponentsScreen"]
  c --> u1["ConfiguratorComponentsScreen"]
  c --> u2["IconDemoScreen"]
```

**Components built on NavHostSpark**

- [ComponentsScreen](spark-catalog-componentsscreen.md)
- [ConfiguratorComponentsScreen](spark-catalog-configuratorcomponentsscreen.md)
- [IconDemoScreen](spark-catalog-icondemoscreen.md)

## Similarity

```mermaid
quadrantChart
    title NavHostSpark
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavHostSpark: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Semantic elements, Valid roles, Required annotations, Defined annotations, Annotation values, Exposed controls, Labels from the page, Button names, Link names, Form field names, Image names, Composed content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
