---
name: ArrowTurnBidirectionalDownRight24Regular
repository: microsoft/fluentui-system-icons
source: es/ArrowTurnBidirectionalDownRight24Regular.js
framework: Vue
written or installed: installed
owner: none
score: 80.29
findings:
  - component description
  - composed content
  - tree shakability
very similar components: none
component version: unknown
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ArrowTurnBidirectionalDownRight24Regular

[← all components](../../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ArrowTurnBidirectionalDownRight24Regular
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["ArrowTurnBidirectionalDownRight24Regular"]{1.0000, 1.0000, 0.0000, 0.6667, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title ArrowTurnBidirectionalDownRight24Regular
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ArrowTurnBidirectionalDownRight24Regular: [0.93, 0.50] radius: 8, color: #1a7f37
    Accessibility: [0.49, 0.54]
    Accessibility16Filled: [0.49, 0.50]
    Accessibility16Regular: [0.49, 0.50]
    Accessibility20Filled: [0.49, 0.50]
    Accessibility20Regular: [0.49, 0.50]
    Accessibility24Filled: [0.49, 0.50]
    Accessibility24Regular: [0.49, 0.50]
    Accessibility28Filled: [0.49, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accessibility](../../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility16Filled](../ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility16Regular](../ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility20Filled](../ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility20Regular](../ac/es-accessibility20regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility24Filled](../ac/es-accessibility24filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility24Regular](../ac/es-accessibility24regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility28Filled](../ac/es-accessibility28filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
