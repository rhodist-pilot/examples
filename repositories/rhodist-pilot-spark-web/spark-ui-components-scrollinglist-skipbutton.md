---
name: ScrollingList.SkipButton
repository: rhodist-pilot/spark-web
source: packages/components/src/scrolling-list/ScrollingListSkipButton.tsx
framework: React
written or installed: written
owner: none
score: 82.2
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - interaction tests
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Button
  - Carousel.NextButton
  - Dialog.CloseButton
  - Drawer.CloseButton
  - IconButton
  - Popover.CloseButton
  - Table.BulkBarClearButton
  - Table.BulkBarSelectAllButton
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ScrollingList.SkipButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollingList.SkipButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ScrollingList.SkipButton"]{1.0000, 1.0000, 0.8000, 0.5625, 0.5385, 0.1667, 1.0000, 0.8819, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["ScrollingList.SkipButton"]
```

## Similarity

```mermaid
quadrantChart
    title ScrollingList.SkipButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollingList.SkipButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.87, 0.55]
    IconButton: [0.85, 0.51]
    Table.BulkBarClearButton: [0.85, 0.56]
    Table.BulkBarSelectAllButton: [0.85, 0.56]
    Popover.CloseButton: [0.84, 0.42]
    Dialog.CloseButton: [0.83, 0.53]
    Drawer.CloseButton: [0.83, 0.53]
    Carousel.NextButton: [0.83, 0.46]
```

The most similar is Button. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [IconButton](spark-ui-components-iconbutton.md) | @spark-ui/components | React | 82.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md) | @spark-ui/components | React | 85.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md) | @spark-ui/components | React | 85.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Popover.CloseButton](spark-ui-components-popover-closebutton.md) | @spark-ui/components | React | 77.4 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Popover.CloseButton has text. |
| [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Dialog.CloseButton has text and room for content. |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Drawer.CloseButton has text and room for content. |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | @spark-ui/components | React | 79.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Carousel.NextButton has an icon that can draw a picture, and has text. |
