---
name: Drawer.Footer
repository: rhodist-pilot/spark-web
source: packages/components/src/drawer/DrawerFooter.tsx
framework: React
written or installed: written
owner: none
score: 76.34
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
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Drawer.Footer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Drawer.Footer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Drawer.Footer"]{1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className. Say what each one controls, which values it accepts and its default. _Effort: small._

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
  c["Drawer.Footer"] --> u0["A11yDrawer"]
```

**Components built on Drawer.Footer**

- [A11yDrawer](spark-a11ydrawer.md)

## Similarity

```mermaid
quadrantChart
    title Drawer.Footer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Drawer.Footer: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Footer: [0.72, 0.52]
    AlertDialog.Header: [0.72, 0.52]
    Carousel: [0.72, 0.59]
    Dialog.Footer: [0.72, 0.52]
    Dialog.Header: [0.72, 0.52]
    Drawer.Header: [0.72, 0.52]
    PageHeader: [0.72, 0.15]
    Popover.Header: [0.72, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only AlertDialog.Footer has room for content in a region. |
| [AlertDialog.Header](spark-ui-components-alertdialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only AlertDialog.Header has room for content in a region. |
| [Carousel](spark-ui-components-carousel.md) | @spark-ui/components | React | 81.5 | Both are regions. Both have a region that can show content. | Only Carousel has room for content in a region. |
| [Dialog.Footer](spark-ui-components-dialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only Dialog.Footer has room for content in a region. |
| [Dialog.Header](spark-ui-components-dialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only Dialog.Header has room for content in a region. |
| [Drawer.Header](spark-ui-components-drawer-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only Drawer.Header has room for content in a region. |
| [PageHeader](../rhodist-pilot-bits-ui/docs-pageheader.md) | docs | Svelte | 55.4 | Both are regions. Both have a region that can show content. | Only PageHeader has room for content in a region. |
| [Popover.Header](spark-ui-components-popover-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only Popover.Header has room for content in a region. |
