---
name: Card.Type
repository: rhodist-pilot/spark-web
source: packages/components/src/card/Type.tsx
framework: React
written or installed: written
owner: none
score: 83.25
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - CalendarHeader
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Card.Type

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Card.Type
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Card.Type"]{1.0000, 0.6667, 0.6875, 0.7400, 0.1667, 1.0000, 0.8819, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: intent. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Card.Type
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Card.Type: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarHeader: [0.77, 0.12]
    AlertDialog.Footer: [0.70, 0.40]
    AlertDialog.Header: [0.70, 0.40]
    Carousel: [0.70, 0.47]
    Dialog.Footer: [0.70, 0.40]
    Dialog.Header: [0.70, 0.40]
    Drawer.Header: [0.70, 0.40]
    PageHeader: [0.70, 0.04]
```

The most similar is CalendarHeader. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarHeader](../rhodist-pilot-bits-ui/bits-ui-calendarheader.md) | bits-ui | Svelte | 60.2 | Both are regions. Both can appear only sometimes, have a region that can show content, and have room for content in a region. | Only CalendarHeader has room for content. |
| [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one can appear only sometimes. |
| [AlertDialog.Header](spark-ui-components-alertdialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one can appear only sometimes. |
| [Carousel](spark-ui-components-carousel.md) | @spark-ui/components | React | 81.5 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one can appear only sometimes. |
| [Dialog.Footer](spark-ui-components-dialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one can appear only sometimes. |
| [Dialog.Header](spark-ui-components-dialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one can appear only sometimes. |
| [Drawer.Header](spark-ui-components-drawer-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one can appear only sometimes. |
| [PageHeader](../rhodist-pilot-bits-ui/docs-pageheader.md) | docs | Svelte | 55.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one can appear only sometimes. |
