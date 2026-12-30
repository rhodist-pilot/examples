---
name: Page
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/accordion/page.tsx
framework: React
written or installed: written
owner: none
score: 58.33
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Page"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 9 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
  p0["Accordion.Content"] --> c["Page"]
  p1["Accordion.Header"] --> c
  p2["Accordion.Item"] --> c
  p3["Accordion.Root"] --> c
  p4["Accordion.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMultiTestControlled: [0.12, 0.82]
    AccordionSingleTestControlled: [0.12, 0.78]
    AccordionTrigger · base-ui/react: [0.12, 0.92]
    AccordionTrigger · radix-ui/react-accordion: [0.12, 0.78]
    AddButton: [0.12, 0.80]
    AlertDialog.Action: [0.12, 0.87]
    AlertDialog.Cancel: [0.12, 0.87]
    AlertDialogAction: [0.12, 0.75]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both have a button. | Only AccordionMultiTestControlled can appear only sometimes and show content, and has a button that can be pressed. Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both have a button. | Only AccordionSingleTestControlled can appear only sometimes and show content, and has a button that can be pressed. Not found in this one: what it is for. |
| [AccordionTrigger · @base-ui/react](../mui-base-ui/base-ui-react-accordiontrigger.md) | @base-ui/react | React | 83.5 | Both have a button. | Only AccordionTrigger · @base-ui/react has a button that can control another part, open and close and show content. Not found in this one: what it is for. |
| [AccordionTrigger · @radix-ui/react-accordion](radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both have a button. | Only AccordionTrigger · @radix-ui/react-accordion has a button that can control another part, open and close and be disabled. Not found in this one: what it is for. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 76.2 | Both have a button. | Only AddButton has a button that can carry a label, show content and be pressed. Not found in this one: what it is for. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both have a button. | Only AlertDialog.Action has a button that can show content and be pressed. Not found in this one: what it is for. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both have a button. | Only AlertDialog.Cancel has a button that can show content and be pressed. Not found in this one: what it is for. |
| [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a button. | Only AlertDialogAction has a button that can show content and be pressed. Not found in this one: what it is for. |
