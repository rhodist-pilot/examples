---
name: AlertDialogTitle
repository: rhodist-pilot/primitives
source: packages/react/alert-dialog/src/alert-dialog.tsx
framework: React
written or installed: written
owner: none
score: 73.31
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AccordionHeader · @base-ui/react
  - AccordionHeader · @radix-ui/react-accordion
  - AlertDialog.Title
  - Dialog.Title
  - DialogTitle · @base-ui/react
  - DialogTitle · @radix-ui/react-dialog
  - Drawer.Title
  - PopoverTitle
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# AlertDialogTitle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertDialogTitle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AlertDialogTitle"]{1.0000, 0.8000, 0.0714, 0.7000, 0.8572, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeAlertDialog. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 48.0 KB of code from outside its repository, most of it from tslib, react-remove-scroll, react-remove-scroll-bar. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DialogPrimitive.Title"] --> c["AlertDialogTitle"]
```

## Similarity

```mermaid
quadrantChart
    title AlertDialogTitle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertDialogTitle: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionHeader · base-ui/react: [0.75, 0.65]
    AccordionHeader · radix-ui/react-accordion: [0.75, 0.49]
    AlertDialog.Title: [0.75, 0.52]
    Dialog.Title: [0.75, 0.52]
    DialogTitle · base-ui/react: [0.75, 0.62]
    DialogTitle · radix-ui/react-dialog: [0.75, 0.51]
    Drawer.Title: [0.75, 0.52]
    PopoverTitle: [0.75, 0.65]
```

The most similar is AccordionHeader · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionHeader · @base-ui/react](../mui-base-ui/base-ui-react-accordionheader.md) | @base-ui/react | React | 82.3 | Both are headings. Both have a heading that can show content. | — |
| [AccordionHeader · @radix-ui/react-accordion](radix-ui-react-accordion-accordionheader.md) | @radix-ui/react-accordion | React | 72.9 | Both are headings. Both have a heading that can show content. | — |
| [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | — |
| [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | — |
| [DialogTitle · @base-ui/react](../mui-base-ui/base-ui-react-dialogtitle.md) | @base-ui/react | React | 80.3 | Both are headings. Both have a heading that can show content. | — |
| [DialogTitle · @radix-ui/react-dialog](radix-ui-react-dialog-dialogtitle.md) | @radix-ui/react-dialog | React | 74.2 | Both are headings. Both have a heading that can show content. | — |
| [Drawer.Title](../rhodist-pilot-spark-web/spark-ui-components-drawer-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | — |
| [PopoverTitle](../mui-base-ui/base-ui-react-popovertitle.md) | @base-ui/react | React | 82.3 | Both are headings. Both have a heading that can show content. | — |
