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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: name. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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

- **Semantic elements, Valid roles, Required annotations, Defined annotations, Annotation values, Exposed controls, Labels from the page, Button names, Link names, Form field names, Image names, Composed content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
