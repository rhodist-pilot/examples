---
name: AcmeFormElement
repository: rhodist-pilot/known-components
source: feature-lit-base-class/src/internal/form-element.ts
framework: Lit
written or installed: written
owner: none
score: 77.2
findings:
  - edge case coverage
  - import hygiene
  - state coverage
  - test existence
  - typed inputs
  - usage examples
very similar components: none
component version: 1.2.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AcmeFormElement

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AcmeFormElement
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AcmeFormElement"]{1.0000, 0.8000, 0.6429, 0.0000, 1.0000, 0.9167, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: name. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title AcmeFormElement
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AcmeFormElement: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Button names, Link names, Form field names, Image names, Custom content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
