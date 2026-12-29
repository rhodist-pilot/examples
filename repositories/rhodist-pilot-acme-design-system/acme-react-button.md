---
name: Button
repository: rhodist-pilot/acme-design-system
source: src/Button/Button.tsx
framework: React
written or installed: written
owner: none
score: 93.25
findings:
  - border tokens
  - edge case coverage
  - few hardcoded values
  - input defaults
  - null tolerance
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - visual regression baseline
very similar components: none
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.0000, 0.8369, 0.9762, 1.0000, 0.8308, 1.0000, 1.0000, 1.0000, 0.7778, 0.7143, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Design Token Compliance

- **Token fallbacks.** The styles have 24 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 3 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Button"] --> u0["Dialog"]
```

**Components built on Button**

- [Dialog](acme-react-dialog.md)

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · fixture/scoring-button-good: [0.66, 0.60]
    Button · spark-ui/components: [0.56, 0.37]
    IconButton: [0.55, 0.33]
    ScrollingList.SkipButton: [0.55, 0.32]
    Table.BulkBarClearButton: [0.55, 0.37]
    Table.BulkBarSelectAllButton: [0.55, 0.37]
    Popover.CloseButton: [0.55, 0.24]
    Dialog.CloseButton: [0.55, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button · @fixture/scoring-button-good](../rhodist-pilot-known-components/fixture-scoring-button-good-button.md) | @fixture/scoring-button-good | React | 99.4 | Both are buttons. Both have a button that can show that it is busy, be disabled and be pressed, and have text that can be hidden. | Only Button · @fixture/scoring-button-good has a button that can stay pressed and respond to keys. |
| [Button · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both are buttons. Both have a button that can show that it is busy, be disabled and be pressed, and have text that can show content. | Only this one has text that can be hidden, and has text in a button and room for content in text. Only Button · @spark-ui/components has a button that can announce changes and show content, and has a status in a button. |
| [IconButton](../rhodist-pilot-spark-web/spark-ui-components-iconbutton.md) | @spark-ui/components | React | 82.8 | Both are buttons. Both have a button that can show that it is busy, be disabled and be pressed, and have text that can show content. | Only this one has text that can be hidden, and has text in a button and room for content in text. Only IconButton has a button that can announce changes and show content, and has a status in a button. |
| [ScrollingList.SkipButton](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-skipbutton.md) | @spark-ui/components | React | 82.2 | Both are buttons. Both have a button that can show that it is busy, be disabled and be pressed, and have text that can show content. | Only this one has text that can be hidden, and has text in a button and room for content in text. Only ScrollingList.SkipButton has a button that can announce changes and show content, and has a status in a button. |
| [Table.BulkBarClearButton](../rhodist-pilot-spark-web/spark-ui-components-table-bulkbarclearbutton.md) | @spark-ui/components | React | 85.7 | Both are buttons. Both have a button that can show that it is busy, be disabled and be pressed, and have text that can show content. | Only this one has text that can be hidden, and has text in a button and room for content in text. Only Table.BulkBarClearButton has a button that can announce changes and show content, and has a status in a button. |
| [Table.BulkBarSelectAllButton](../rhodist-pilot-spark-web/spark-ui-components-table-bulkbarselectallbutton.md) | @spark-ui/components | React | 85.7 | Both are buttons. Both have a button that can show that it is busy, be disabled and be pressed, and have text that can show content. | Only this one has text that can be hidden, and has text in a button and room for content in text. Only Table.BulkBarSelectAllButton has a button that can announce changes and show content, and has a status in a button. |
| [Popover.CloseButton](../rhodist-pilot-spark-web/spark-ui-components-popover-closebutton.md) | @spark-ui/components | React | 77.4 | Both are buttons. Both have a button that can show that it is busy, be disabled and be pressed, and have text that can show content. | Only this one has text that can be hidden, and has text in a button and room for content in text. Only Popover.CloseButton has a button that can announce changes and show content, and has a status in a button. |
| [Dialog.CloseButton](../rhodist-pilot-spark-web/spark-ui-components-dialog-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can show that it is busy, be disabled and be pressed, and have text that can show content. | Only this one has text that can be hidden, and has text in a button and room for content in text. Only Dialog.CloseButton has a button that can announce changes and show content, and has a status in a button. |
