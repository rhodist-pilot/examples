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
  curve c["Button"]{1.0000, 0.8369, 0.9762, 1.0000, 0.8308, 1.0000, 1.0000, 1.0000, 0.7778, 0.7143, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### Design Token Compliance

- **Token resolution safety.** 24 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (3 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Dependency weight.** The component delivers 0.4 KB of code from outside its repository, most of it from clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
