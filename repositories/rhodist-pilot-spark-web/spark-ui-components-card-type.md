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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: intent. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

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
