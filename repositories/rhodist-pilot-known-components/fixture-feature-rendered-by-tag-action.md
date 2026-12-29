---
name: Action
repository: rhodist-pilot/known-components
source: feature-rendered-by-tag/src/action/action.component.ts
framework: Angular
written or installed: written
owner: none
score: 77.93
findings:
  - changelog
  - component description
  - edge case coverage
  - labels from page
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - Submit
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Action

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Action
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Action"]{0.8125, 1.0000, 1.0000, 0.4286, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Action"] --> u0["Submit"]
```

**Components built on Action**

- [Submit](fixture-feature-rendered-by-tag-submit.md)

## Similarity

```mermaid
quadrantChart
    title Action
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Action: [0.93, 0.50] radius: 8, color: #1a7f37
    Submit: [0.82, 0.50]
    ChipDashed: [0.66, 0.69]
    FilledIconButton: [0.66, 0.65]
    IconButton · spark: [0.66, 0.65]
    AppButton: [0.59, 0.29]
    PaginationNextButton: [0.51, 0.32]
    PaginationPrevButton: [0.51, 0.32]
    IconButton · acme/react: [0.51, 0.23]
```

The most similar is Submit. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Submit](fixture-feature-rendered-by-tag-submit.md) | @fixture/feature-rendered-by-tag | Angular | 77.9 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | — |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only ChipDashed has a button that can be pressed. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only FilledIconButton has a button that can be pressed. |
| [IconButton · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only IconButton · spark has a button that can be pressed. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only AppButton can appear only sometimes, has a button that can be pressed, and has text in a button. |
| [PaginationNextButton](../rhodist-pilot-bits-ui/bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only PaginationNextButton can appear only sometimes, and has a button that can respond to keys and be pressed. |
| [PaginationPrevButton](../rhodist-pilot-bits-ui/bits-ui-paginationprevbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can be disabled and show content, and have room for content in a button. | Only PaginationPrevButton can appear only sometimes, and has a button that can respond to keys and be pressed. |
| [IconButton · @acme/react](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both have a button that can be disabled and show content. | Only this one has room for content in a button. Only IconButton · @acme/react has a button that can carry a label and be pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
