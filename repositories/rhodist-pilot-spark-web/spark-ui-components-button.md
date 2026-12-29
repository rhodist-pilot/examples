---
name: Button
repository: rhodist-pilot/spark-web
source: packages/components/src/button/Button.tsx
framework: React
written or installed: written
owner: none
score: 85.5
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small dependency tree
  - small files
  - tree shakability
  - visual regression baseline
very similar components:
  - Carousel.NextButton
  - Dialog.CloseButton
  - Drawer.CloseButton
  - IconButton
  - Popover.CloseButton
  - ScrollingList.SkipButton
  - Table.BulkBarClearButton
  - Table.BulkBarSelectAllButton
component version: 18.3.0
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Button"]{1.0000, 1.0000, 0.8673, 0.6958, 0.8000, 0.1667, 0.8239, 0.8819, 1.0000, 0.7333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, children, disabled, shape, size, className, underline. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 364 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Spinner"] --> c["Button"]
  c --> u0["A11yAlertDialog"]
  c --> u1["A11yBadge"]
  c --> u2["A11yButton"]
  c --> u3["A11yDialog"]
  c --> u4["A11yDrawer"]
  c --> u5["A11yInput"]
  c --> u6["A11yMenu"]
  c --> u7["A11yPopover"]
  c --> u8["ComboboxWithinDialog"]
  c --> u9["ComponentDecisionGuide"]
  c --> u10["11 more"]
```

**Components built on Button**

- [A11yAlertDialog](spark-a11yalertdialog.md)
- [A11yBadge](spark-a11ybadge.md)
- [A11yButton](spark-a11ybutton.md)
- [A11yDialog](spark-a11ydialog.md)
- [A11yDrawer](spark-a11ydrawer.md)
- [A11yInput](spark-a11yinput.md)
- [A11yMenu](spark-a11ymenu.md)
- [A11yPopover](spark-a11ypopover.md)
- [ComboboxWithinDialog](spark-comboboxwithindialog.md)
- [ComponentDecisionGuide](spark-componentdecisionguide.md)

<details>
<summary>11 more</summary>

- [ComponentGuide](spark-componentguide.md)
- [DialogForm](spark-dialogform.md)
- [DrawerForm](spark-drawerform.md)
- [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)
- [IconButton](spark-ui-components-iconbutton.md)
- [Pagination.Item](spark-ui-components-pagination-item.md)
- [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md)
- [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md)
- [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md)
- [Tabs.List](spark-ui-components-tabs-list.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButton: [0.87, 0.45]
    ScrollingList.SkipButton: [0.87, 0.45]
    Table.BulkBarClearButton: [0.87, 0.50]
    Table.BulkBarSelectAllButton: [0.87, 0.50]
    Popover.CloseButton: [0.86, 0.36]
    Dialog.CloseButton: [0.85, 0.47]
    Drawer.CloseButton: [0.85, 0.47]
    Carousel.NextButton: [0.84, 0.40]
```

The most similar is IconButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconButton](spark-ui-components-iconbutton.md) | @spark-ui/components | React | 82.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) | @spark-ui/components | React | 82.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md) | @spark-ui/components | React | 85.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md) | @spark-ui/components | React | 85.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Popover.CloseButton](spark-ui-components-popover-closebutton.md) | @spark-ui/components | React | 77.4 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Popover.CloseButton has text. |
| [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Dialog.CloseButton has text and room for content. |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Drawer.CloseButton has text and room for content. |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | @spark-ui/components | React | 79.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Carousel.NextButton has an icon that can show content and draw a picture, and has text. |
