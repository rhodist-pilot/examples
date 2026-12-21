---
name: PredictiveBackHandler
repository: compose/material3
source: androidMain/androidx/compose/material3/internal/BackHandler.android.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 70.31
findings:
  - component description
  - element access
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - style overrides
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PredictiveBackHandler

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PredictiveBackHandler
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["PredictiveBackHandler"]{1.0000, 0.7500, 0.0000, 0.4286, 1.0000, 1.0000, 0.3333, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: enabled, onBack. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["PredictiveBackHandler"] --> u0["DrawerPredictiveBackHandler"]
```

**Components built on PredictiveBackHandler**

- [DrawerPredictiveBackHandler](material3-drawerpredictivebackhandler.md)

## Similarity

```mermaid
quadrantChart
    title PredictiveBackHandler
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PredictiveBackHandler: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Semantic elements, Valid roles, Required annotations, Defined annotations, Annotation values, Exposed controls, Labels from the page, Button names, Link names, Form field names, Image names, Composed content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
