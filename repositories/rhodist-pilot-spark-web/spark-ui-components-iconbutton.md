---
name: IconButton
repository: rhodist-pilot/spark-web
source: packages/components/src/icon-button/IconButton.tsx
framework: React
written or installed: written
owner: none
score: 82.79
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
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
  - Popover.CloseButton
  - ScrollingList.SkipButton
  - Table.BulkBarClearButton
  - Table.BulkBarSelectAllButton
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# IconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["IconButton"]{1.0000, 1.0000, 0.8738, 0.6971, 0.8000, 0.1667, 0.9167, 0.8819, 0.4167, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, ref, disabled, shape, size, className. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["IconButton"]
  c --> u0["A11yCollapsible"]
  c --> u1["A11yIconButton"]
  c --> u2["A11yLinkBox"]
  c --> u3["Avatar.Action"]
  c --> u4["Carousel.NextButton"]
  c --> u5["Carousel.PrevButton"]
  c --> u6["Combobox.Disclosure"]
  c --> u7["Dialog.CloseButton"]
  c --> u8["Drawer.CloseButton"]
  c --> u9["FileUpload.ItemDeleteTrigger"]
  c --> u10["8 more"]
```

**Components built on IconButton**

- [A11yCollapsible](spark-a11ycollapsible.md)
- [A11yIconButton](spark-a11yiconbutton.md)
- [A11yLinkBox](spark-a11ylinkbox.md)
- [Avatar.Action](spark-ui-components-avatar-action.md)
- [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md)
- [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md)
- [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md)
- [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md)
- [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md)
- [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md)

<details>
<summary>8 more</summary>

- [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md)
- [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md)
- [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md)
- [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md)
- [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md)
- [Popover.CloseButton](spark-ui-components-popover-closebutton.md)
- [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md)
- [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md)

</details>

## Similarity

```mermaid
quadrantChart
    title IconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.87, 0.55]
    ScrollingList.SkipButton: [0.85, 0.49]
    Table.BulkBarClearButton: [0.85, 0.55]
    Table.BulkBarSelectAllButton: [0.85, 0.55]
    Popover.CloseButton: [0.84, 0.41]
    Dialog.CloseButton: [0.83, 0.52]
    Drawer.CloseButton: [0.83, 0.52]
    Carousel.NextButton: [0.83, 0.45]
```

The most similar is Button. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) | @spark-ui/components | React | 82.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md) | @spark-ui/components | React | 85.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md) | @spark-ui/components | React | 85.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Popover.CloseButton](spark-ui-components-popover-closebutton.md) | @spark-ui/components | React | 77.4 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Popover.CloseButton has text. |
| [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Dialog.CloseButton has text and room for content. |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Drawer.CloseButton has text and room for content. |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | @spark-ui/components | React | 79.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Carousel.NextButton has an icon that can draw a picture, and has text. |
