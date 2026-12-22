---
name: TextField
repository: compose/material3
source: commonMain/androidx/compose/material3/TextField.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 75.99
findings:
  - component description
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - loading state handling
  - no dead code
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TextField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextField
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["TextField"]{1.0000, 0.6753, 0.5714, 0.5477, 0.4333, 1.0000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Code Quality

- **Deferred work.** Resolve or file issues for the 5 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 47. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 2574 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: label (slot), placeholder (slot), leadingIcon (slot), trailingIcon (slot), prefix (slot), suffix (slot), supportingText (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TextField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextField: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Semantic elements, Valid roles, Required annotations, Defined annotations, Annotation values, Exposed controls, Labels from the page, Button names, Link names, Form field names, Image names.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
