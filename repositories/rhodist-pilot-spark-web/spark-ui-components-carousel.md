---
name: Carousel
repository: rhodist-pilot/spark-web
source: packages/components/src/carousel/Carousel.tsx
framework: React
written or installed: written
owner: none
score: 81.49
findings:
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - no debug output
  - null tolerance
  - semantic elements
  - small dependency tree
  - small files
  - tree shakability
  - visual regression baseline
very similar components:
  - AlertDialog.Footer
  - AlertDialog.Header
  - Dialog.Footer
  - Dialog.Header
  - Drawer.Header
  - PageHeader
  - Popover.Header
  - Scaffold
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Carousel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Carousel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Carousel"]{0.8000, 1.0000, 0.7418, 0.9167, 0.7692, 0.1667, 0.7081, 0.8819, 1.0000, 0.6000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._
- **File size.** The component is 751 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Carousel.stories.tsx:205`: Use of incorrect `href` for the 'a' element.
  - `Carousel.stories.tsx:653`: Use of incorrect `href` for the 'a' element.

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: children, className, scrollBehavior, onPageChange, pagePickerInset. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CarouselContext"] --> c["Carousel"]
  c --> u0["OneSlidePerMove"]
  c --> u1["TwoSlidesPerPage"]
```

**Components built on Carousel**

- [OneSlidePerMove](spark-oneslidepermove.md)
- [TwoSlidesPerPage](spark-twoslidesperpage.md)

## Similarity

```mermaid
quadrantChart
    title Carousel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Carousel: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Footer: [0.77, 0.43]
    AlertDialog.Header: [0.77, 0.43]
    Dialog.Footer: [0.77, 0.43]
    Dialog.Header: [0.77, 0.43]
    Drawer.Header: [0.77, 0.43]
    PageHeader: [0.77, 0.07]
    Popover.Header: [0.77, 0.43]
    Scaffold: [0.77, 0.44]
```

The most similar is AlertDialog.Footer. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [AlertDialog.Header](spark-ui-components-alertdialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Dialog.Footer](spark-ui-components-dialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Dialog.Header](spark-ui-components-dialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Drawer.Header](spark-ui-components-drawer-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [PageHeader](../rhodist-pilot-bits-ui/docs-pageheader.md) | docs | Svelte | 55.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Popover.Header](spark-ui-components-popover-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Scaffold](../rhodist-pilot-spark-android/spark-scaffold.md) | spark | Jetpack Compose | 77.7 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
