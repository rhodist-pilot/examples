---
name: Submit
repository: rhodist-pilot/known-components
source: feature-rendered-by-tag/src/submit/submit.component.ts
framework: Angular
written or installed: written
owner: none
score: 77.86
findings:
  - changelog
  - component description
  - edge case coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - Action
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Submit

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Submit
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Submit"]{1.0000, 1.0000, 0.4286, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["acme-action"] --> c["Submit"]
```

## Similarity

```mermaid
quadrantChart
    title Submit
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Submit: [0.93, 0.50] radius: 8, color: #1a7f37
    Action: [0.82, 0.50]
    ChipDashed: [0.66, 0.69]
    FilledIconButton: [0.66, 0.65]
    IconButton · spark: [0.66, 0.65]
    AppButton: [0.59, 0.29]
    PaginationNextButton: [0.51, 0.32]
    PaginationPrevButton: [0.51, 0.32]
    IconButton · acme/react: [0.51, 0.24]
```

The most similar is Action. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Action](fixture-feature-rendered-by-tag-action.md) | @fixture/feature-rendered-by-tag | Angular | 77.9 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | — |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only ChipDashed has a button that can be pressed. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only FilledIconButton has a button that can be pressed. |
| [IconButton · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only IconButton · spark has a button that can be pressed. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only AppButton can appear only sometimes, has a button that can be pressed, and has text in a button. |
| [PaginationNextButton](../rhodist-pilot-bits-ui/bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only PaginationNextButton can appear only sometimes, and has a button that can respond to keys and be pressed. |
| [PaginationPrevButton](../rhodist-pilot-bits-ui/bits-ui-paginationprevbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only PaginationPrevButton can appear only sometimes, and has a button that can respond to keys and be pressed. |
| [IconButton · @acme/react](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both have a button that can be disabled and show content. | Only this one has room for content in a button. Only IconButton · @acme/react has a button that can carry a label and be pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
