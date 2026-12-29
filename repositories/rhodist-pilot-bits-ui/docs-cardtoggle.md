---
name: CardToggle
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/homepage/card-toggle.svelte
framework: Svelte
written or installed: written
owner: none
score: 56.88
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CardToggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CardToggle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["CardToggle"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 0.8696}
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

- **Translatable text.** The component has 30 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 9.3 KB of code from outside its repository, mostly from phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Avatar.Fallback"] --> c["CardToggle"]
  p1["Avatar.Image"] --> c
  p2["Avatar.Root"] --> c
  p3["Cardholder"] --> c
  p4["DotsThreeVertical"] --> c
  p5["DropdownMenu.Content"] --> c
  p6["DropdownMenu.Item"] --> c
  p7["DropdownMenu.Portal"] --> c
  p8["DropdownMenu.Root"] --> c
  p9["DropdownMenu.Trigger"] --> c
  p10["5 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CardToggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CardToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionHeader · base-ui/react: [0.42, 0.92]
    AccordionHeader · radix-ui/react-accordion: [0.42, 0.77]
    AlertDialog.Title: [0.42, 0.80]
    AlertDialogTitle: [0.42, 0.77]
    Dialog.Title: [0.42, 0.80]
    DialogTitle · base-ui/react: [0.42, 0.89]
    DialogTitle · radix-ui/react-dialog: [0.42, 0.79]
    Drawer.Title: [0.42, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionHeader · @base-ui/react](../mui-base-ui/base-ui-react-accordionheader.md) | @base-ui/react | React | 82.3 | Both have a heading that can show content. | Only this one has text that can show content. Not found in this one: what it is for. |
| [AccordionHeader · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionheader.md) | @radix-ui/react-accordion | React | 72.9 | Both have a heading that can show content. | Only this one has text that can show content. Not found in this one: what it is for. |
| [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading that can show content. | Only this one has text that can show content. Not found in this one: what it is for. |
| [AlertDialogTitle](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a heading that can show content. | Only this one has text that can show content. Not found in this one: what it is for. |
| [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading that can show content. | Only this one has text that can show content. Not found in this one: what it is for. |
| [DialogTitle · @base-ui/react](../mui-base-ui/base-ui-react-dialogtitle.md) | @base-ui/react | React | 80.3 | Both have a heading that can show content. | Only this one has text that can show content. Not found in this one: what it is for. |
| [DialogTitle · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtitle.md) | @radix-ui/react-dialog | React | 74.2 | Both have a heading that can show content. | Only this one has text that can show content. Not found in this one: what it is for. |
| [Drawer.Title](../rhodist-pilot-spark-web/spark-ui-components-drawer-title.md) | @spark-ui/components | React | 74.6 | Both have a heading that can show content. | Only this one has text that can show content. Not found in this one: what it is for. |
