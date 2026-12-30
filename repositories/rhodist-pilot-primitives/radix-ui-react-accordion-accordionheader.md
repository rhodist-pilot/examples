---
name: AccordionHeader
repository: rhodist-pilot/primitives
source: packages/react/accordion/src/accordion.tsx
framework: React
written or installed: written
owner: none
score: 72.9
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AccordionHeader · @base-ui/react
  - AlertDialog.Title
  - AlertDialogTitle
  - Dialog.Title
  - DialogTitle · @base-ui/react
  - DialogTitle · @radix-ui/react-dialog
  - Drawer.Title
  - PopoverTitle
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# AccordionHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionHeader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AccordionHeader"]{1.0000, 0.8000, 0.0714, 0.8200, 0.5715, 0.8633, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeAccordion. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 9 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 432 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.h3"] --> c["AccordionHeader"]
```

## Similarity

```mermaid
quadrantChart
    title AccordionHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionHeader · radix-ui/react-accordion: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionHeader · base-ui/react: [0.75, 0.66]
    AlertDialog.Title: [0.75, 0.53]
    AlertDialogTitle: [0.75, 0.51]
    Dialog.Title: [0.75, 0.53]
    DialogTitle · base-ui/react: [0.75, 0.62]
    DialogTitle · radix-ui/react-dialog: [0.75, 0.52]
    Drawer.Title: [0.75, 0.53]
    PopoverTitle: [0.75, 0.66]
```

The most similar is AccordionHeader · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionHeader · @base-ui/react](../mui-base-ui/base-ui-react-accordionheader.md) | @base-ui/react | React | 82.3 | Both are headings. Both have a heading that can show content. | — |
| [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | — |
| [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are headings. Both have a heading that can show content. | — |
| [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | — |
| [DialogTitle · @base-ui/react](../mui-base-ui/base-ui-react-dialogtitle.md) | @base-ui/react | React | 80.3 | Both are headings. Both have a heading that can show content. | — |
| [DialogTitle · @radix-ui/react-dialog](radix-ui-react-dialog-dialogtitle.md) | @radix-ui/react-dialog | React | 74.2 | Both are headings. Both have a heading that can show content. | — |
| [Drawer.Title](../rhodist-pilot-spark-web/spark-ui-components-drawer-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | — |
| [PopoverTitle](../mui-base-ui/base-ui-react-popovertitle.md) | @base-ui/react | React | 82.3 | Both are headings. Both have a heading that can show content. | — |
