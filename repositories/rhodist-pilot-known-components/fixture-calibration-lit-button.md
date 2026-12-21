---
name: Button
repository: rhodist-pilot/known-components
source: calibration-lit/src/Button/Button.ts
framework: Lit
written or installed: written
owner: none
score: 95.11
findings:
  - edge case coverage
  - import hygiene
  - labels from page
  - visual regression baseline
very similar components:
  - Button · @fixture/calibration-angular
  - Button · @fixture/calibration-react
  - Button · @fixture/calibration-svelte
  - Button · @fixture/calibration-svelte4
  - Button · @fixture/calibration-vue
  - Button · @fixture/calibration-webcomponents
component version: 2.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{0.8636, 1.0000, 1.0000, 1.0000, 0.8308, 1.0000, 0.9167, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · fixture/calibration-lit: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · fixture/calibration-angular: [0.89, 0.51]
    Button · fixture/calibration-react: [0.89, 0.52]
    Button · fixture/calibration-svelte: [0.89, 0.53]
    Button · fixture/calibration-svelte4: [0.89, 0.55]
    Button · fixture/calibration-vue: [0.89, 0.55]
    Button · fixture/calibration-webcomponents: [0.89, 0.51]
    Button · fixture/scoring-button-good: [0.68, 0.57]
    Toggle: [0.55, 0.13]
```

The most similar is Button · @fixture/calibration-angular. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) | @fixture/calibration-angular | Angular | 95.8 | Both are buttons. Both have a button that can stay pressed, show that it is busy, respond to keys and carry a label. | — |
| [Button · @fixture/calibration-react](fixture-calibration-react-button.md) | @fixture/calibration-react | React | 96.6 | Both are buttons. Both have a button that can stay pressed, show that it is busy, respond to keys and carry a label. | — |
| [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) | @fixture/calibration-svelte | Svelte | 97.2 | Both are buttons. Both have a button that can stay pressed, show that it is busy, respond to keys and carry a label. | — |
| [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) | @fixture/calibration-svelte4 | Svelte | 97.9 | Both are buttons. Both have a button that can stay pressed, show that it is busy, respond to keys and carry a label. | — |
| [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) | @fixture/calibration-vue | Vue | 97.9 | Both are buttons. Both have a button that can stay pressed, show that it is busy, respond to keys and carry a label. | — |
| [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) | @fixture/calibration-webcomponents | Web Components | 95.8 | Both are buttons. Both have a button that can stay pressed, show that it is busy, respond to keys and carry a label. | — |
| [Button · @fixture/scoring-button-good](fixture-scoring-button-good-button.md) | @fixture/scoring-button-good | React | 99.4 | Both are buttons. Both have a button that can stay pressed, show that it is busy and respond to keys, and have text that can be hidden. | Only this one has a button that can carry a label and show content, and has room for content in a button. Only Button · @fixture/scoring-button-good has text that can show content, and has text in a button and room for content in text. |
| [Toggle](../rhodist-pilot-bits-ui/bits-ui-toggle.md) | bits-ui | Svelte | 72.7 | Both are buttons. Both have a button that can stay pressed, be disabled, show content and be pressed. | Only this one has a button that can show that it is busy, respond to keys and carry a label. Only Toggle has room for content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
