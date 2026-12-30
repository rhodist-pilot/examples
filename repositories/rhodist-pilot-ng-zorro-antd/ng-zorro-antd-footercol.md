---
name: FooterCol
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/footer/footer-col.component.ts
framework: Angular
written or installed: written
owner: none
score: 66.33
findings:
  - component description
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# FooterCol

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FooterCol
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["FooterCol"]{1.0000, 0.8000, 0.0714, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: title. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `footer-col.component.ts:1`: Identifier 'Input' is imported but never used.

## Similarity

```mermaid
quadrantChart
    title FooterCol
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FooterCol: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionHeader · base-ui/react: [0.73, 0.77]
    AccordionHeader · radix-ui/react-accordion: [0.73, 0.61]
    AlertDialog.Title: [0.73, 0.64]
    AlertDialogTitle: [0.73, 0.62]
    Dialog.Title: [0.73, 0.64]
    DialogTitle · base-ui/react: [0.73, 0.73]
    DialogTitle · radix-ui/react-dialog: [0.73, 0.63]
    Drawer.Title: [0.73, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionHeader · @base-ui/react](../mui-base-ui/base-ui-react-accordionheader.md) | @base-ui/react | React | 82.3 | Both are headings. Both have a heading that can show content. | Only this one has room for content. |
| [AccordionHeader · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionheader.md) | @radix-ui/react-accordion | React | 72.9 | Both are headings. Both have a heading that can show content. | Only this one has room for content. |
| [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | Only this one has room for content. |
| [AlertDialogTitle](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are headings. Both have a heading that can show content. | Only this one has room for content. |
| [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | Only this one has room for content. |
| [DialogTitle · @base-ui/react](../mui-base-ui/base-ui-react-dialogtitle.md) | @base-ui/react | React | 80.3 | Both are headings. Both have a heading that can show content. | Only this one has room for content. |
| [DialogTitle · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtitle.md) | @radix-ui/react-dialog | React | 74.2 | Both are headings. Both have a heading that can show content. | Only this one has room for content. |
| [Drawer.Title](../rhodist-pilot-spark-web/spark-ui-components-drawer-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | Only this one has room for content. |
