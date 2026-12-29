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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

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
