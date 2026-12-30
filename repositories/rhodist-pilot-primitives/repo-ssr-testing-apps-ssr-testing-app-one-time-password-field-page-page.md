---
name: Page
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/one-time-password-field/page.tsx
framework: React
written or installed: written
owner: none
score: 53.05
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - no known vulnerabilities
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Page

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Page"]{1.0000, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["OneTimePasswordField.HiddenInput"] --> c["Page"]
  p1["OneTimePasswordField.Input"] --> c
  p2["OneTimePasswordField.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionHeader · base-ui/react: [0.13, 0.97]
    AccordionHeader · radix-ui/react-accordion: [0.13, 0.83]
    AlertDialog.Title: [0.13, 0.86]
    AlertDialogTitle: [0.13, 0.84]
    CollapsibleDemo: [0.13, 0.57]
    CollapsibleDemoTransitions: [0.13, 0.57]
    Dialog.Title: [0.13, 0.86]
    DialogTitle: [0.13, 0.95]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionHeader · @base-ui/react](../mui-base-ui/base-ui-react-accordionheader.md) | @base-ui/react | React | 82.3 | Both have a heading. | Only AccordionHeader · @base-ui/react has a heading that can show content. Not found in this one: what it is for. |
| [AccordionHeader · @radix-ui/react-accordion](radix-ui-react-accordion-accordionheader.md) | @radix-ui/react-accordion | React | 72.9 | Both have a heading. | Only AccordionHeader · @radix-ui/react-accordion has a heading that can show content. Not found in this one: what it is for. |
| [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading. | Only AlertDialog.Title has a heading that can show content. Not found in this one: what it is for. |
| [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a heading. | Only AlertDialogTitle has a heading that can show content. Not found in this one: what it is for. |
| [CollapsibleDemo](../rhodist-pilot-bits-ui/docs-collapsibledemo.md) | docs | Svelte | 57.5 | Both have a heading. | Not found in either: what it is for. |
| [CollapsibleDemoTransitions](../rhodist-pilot-bits-ui/docs-collapsibledemotransitions.md) | docs | Svelte | 57.5 | Both have a heading. | Only CollapsibleDemoTransitions can appear only sometimes. Not found in either: what it is for. |
| [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading. | Only Dialog.Title has a heading that can show content. Not found in this one: what it is for. |
| [DialogTitle](../mui-base-ui/base-ui-react-dialogtitle.md) | @base-ui/react | React | 80.3 | Both have a heading. | Only DialogTitle has a heading that can show content. Not found in this one: what it is for. |
