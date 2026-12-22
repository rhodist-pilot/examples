---
name: Button
repository: rhodist-pilot/known-components
source: scoring-button-good/src/Button/Button.tsx
framework: React
written or installed: written
owner: none
score: 99.39
findings:
  - translatable text
very similar components: none
component version: 3.2.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.8519, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · fixture/scoring-button-good: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · fixture/calibration-angular: [0.68, 0.44]
    Button · fixture/calibration-lit: [0.68, 0.43]
    Button · fixture/calibration-react: [0.68, 0.45]
    Button · fixture/calibration-svelte: [0.68, 0.46]
    Button · fixture/calibration-svelte4: [0.68, 0.48]
    Button · fixture/calibration-vue: [0.68, 0.48]
    Button · fixture/calibration-webcomponents: [0.68, 0.44]
    Button · acme/react: [0.66, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) | @fixture/calibration-angular | Angular | 95.8 | Both are buttons. Both have a button that can stay pressed, show that it is busy and respond to keys, and have text that can be hidden. | Only this one has text that can show content, and has text in a button and room for content in text. Only Button · @fixture/calibration-angular has a button that can carry a label and show content, and has room for content in a button. |
| [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md) | @fixture/calibration-lit | Lit | 95.1 | Both are buttons. Both have a button that can stay pressed, show that it is busy and respond to keys, and have text that can be hidden. | Only this one has text that can show content, and has text in a button and room for content in text. Only Button · @fixture/calibration-lit has a button that can carry a label and show content, and has room for content in a button. |
| [Button · @fixture/calibration-react](fixture-calibration-react-button.md) | @fixture/calibration-react | React | 96.6 | Both are buttons. Both have a button that can stay pressed, show that it is busy and respond to keys, and have text that can be hidden. | Only this one has text that can show content, and has text in a button and room for content in text. Only Button · @fixture/calibration-react has a button that can carry a label and show content, and has room for content in a button. |
| [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) | @fixture/calibration-svelte | Svelte | 97.2 | Both are buttons. Both have a button that can stay pressed, show that it is busy and respond to keys, and have text that can be hidden. | Only this one has text that can show content, and has text in a button and room for content in text. Only Button · @fixture/calibration-svelte has a button that can carry a label and show content, and has room for content in a button. |
| [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) | @fixture/calibration-svelte4 | Svelte | 97.9 | Both are buttons. Both have a button that can stay pressed, show that it is busy and respond to keys, and have text that can be hidden. | Only this one has text that can show content, and has text in a button and room for content in text. Only Button · @fixture/calibration-svelte4 has a button that can carry a label and show content, and has room for content in a button. |
| [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) | @fixture/calibration-vue | Vue | 97.9 | Both are buttons. Both have a button that can stay pressed, show that it is busy and respond to keys, and have text that can be hidden. | Only this one has text that can show content, and has text in a button and room for content in text. Only Button · @fixture/calibration-vue has a button that can carry a label and show content, and has room for content in a button. |
| [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) | @fixture/calibration-webcomponents | Web Components | 95.8 | Both are buttons. Both have a button that can stay pressed, show that it is busy and respond to keys, and have text that can be hidden. | Only this one has text that can show content, and has text in a button and room for content in text. Only Button · @fixture/calibration-webcomponents has a button that can carry a label and show content, and has room for content in a button. |
| [Button · @acme/react](../rhodist-pilot-acme-design-system/acme-react-button.md) | @acme/react | React | 93.3 | Both are buttons. Both have a button that can show that it is busy, be disabled and be pressed, and have text that can be hidden. | Only this one has a button that can stay pressed and respond to keys. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
