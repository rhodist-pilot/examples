---
name: Table.BulkBarSelectAllButton
repository: rhodist-pilot/spark-web
source: packages/components/src/table/TableBulkBar.tsx
framework: React
written or installed: written
owner: none
score: 85.72
findings:
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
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
  - ScrollingList.SkipButton
  - Table.BulkBarClearButton
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Table.BulkBarSelectAllButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Table.BulkBarSelectAllButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Table.BulkBarSelectAllButton"]{1.0000, 1.0000, 0.8429, 0.9318, 0.8308, 0.1667, 1.0000, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: ref, className, children. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Table.BulkBarSelectAllButton"]
```

## Similarity

```mermaid
quadrantChart
    title Table.BulkBarSelectAllButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Table.BulkBarSelectAllButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.87, 0.50]
    IconButton: [0.85, 0.45]
    ScrollingList.SkipButton: [0.85, 0.44]
    Table.BulkBarClearButton: [0.85, 0.50]
    Popover.CloseButton: [0.84, 0.36]
    Dialog.CloseButton: [0.83, 0.47]
    Drawer.CloseButton: [0.83, 0.47]
    Carousel.NextButton: [0.83, 0.40]
```

The most similar is Button. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [IconButton](spark-ui-components-iconbutton.md) | @spark-ui/components | React | 82.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) | @spark-ui/components | React | 82.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md) | @spark-ui/components | React | 85.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Popover.CloseButton](spark-ui-components-popover-closebutton.md) | @spark-ui/components | React | 77.4 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Popover.CloseButton has text. |
| [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Dialog.CloseButton has text and room for content. |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Drawer.CloseButton has text and room for content. |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | @spark-ui/components | React | 79.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Carousel.NextButton has an icon that can draw a picture, and has text. |
