---
name: Dialog.Header
repository: rhodist-pilot/spark-web
source: packages/components/src/dialog/DialogHeader.tsx
framework: React
written or installed: written
owner: none
score: 77.43
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - AlertDialog.Footer
  - AlertDialog.Header
  - Carousel
  - Dialog.Footer
  - Drawer.Header
  - PageHeader
  - Popover.Header
  - Scaffold
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Dialog.Header

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dialog.Header
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dialog.Header"]{1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Dialog.Header"] --> u0["A11yDialog"]
  c --> u1["ComboboxWithinDialog"]
  c --> u2["DialogForm"]
  c --> u3["DropdownWithinDialog"]
```

**Components built on Dialog.Header**

- [A11yDialog](spark-a11ydialog.md)
- [ComboboxWithinDialog](spark-comboboxwithindialog.md)
- [DialogForm](spark-dialogform.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Dialog.Header
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog.Header: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Footer: [0.77, 0.50]
    AlertDialog.Header: [0.77, 0.50]
    Carousel: [0.77, 0.57]
    Dialog.Footer: [0.77, 0.50]
    Drawer.Header: [0.77, 0.50]
    PageHeader: [0.77, 0.13]
    Popover.Header: [0.77, 0.50]
    Scaffold: [0.77, 0.50]
```

The most similar is AlertDialog.Footer. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [AlertDialog.Header](spark-ui-components-alertdialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Carousel](spark-ui-components-carousel.md) | @spark-ui/components | React | 81.5 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Dialog.Footer](spark-ui-components-dialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Drawer.Header](spark-ui-components-drawer-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [PageHeader](../rhodist-pilot-bits-ui/docs-pageheader.md) | docs | Svelte | 55.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Popover.Header](spark-ui-components-popover-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Scaffold](../rhodist-pilot-spark-android/spark-scaffold.md) | spark | Jetpack Compose | 77.7 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
