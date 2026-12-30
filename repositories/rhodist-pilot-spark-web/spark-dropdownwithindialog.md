---
name: DropdownWithinDialog
repository: rhodist-pilot/spark-web
source: e2e/components/dropdown-within-dialog/index.tsx
framework: React
written or installed: written
owner: none
score: 67.96
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DropdownWithinDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownWithinDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["DropdownWithinDialog"]{1.0000, 1.0000, 0.5000, 0.1000, 0.7692, 0.4286, 0.9167, 0.6486, 0.1000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 9 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 729.0 KB of code from outside its repository, mostly from @base-ui/react, downshift, @base-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["DropdownWithinDialog"]
  p1["Dialog"] --> c
  p2["Dialog.Body"] --> c
  p3["Dialog.CloseButton"] --> c
  p4["Dialog.Content"] --> c
  p5["Dialog.Header"] --> c
  p6["Dialog.Overlay"] --> c
  p7["Dialog.Portal"] --> c
  p8["Dialog.Title"] --> c
  p9["Dialog.Trigger"] --> c
  p10["8 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DropdownWithinDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownWithinDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yDrawer: [0.53, 0.36]
    A11yAlertDialog: [0.52, 0.36]
    DropdownWithAdjacentButtons: [0.49, 0.51]
    DialogForm: [0.48, 0.49]
    DrawerForm: [0.48, 0.49]
    ComboboxWithinDialog: [0.47, 0.50]
    A11yDialog: [0.37, 0.36]
    DropdownField: [0.36, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both have text that can control another part, have a dialog that can show content, have a region that can show content, and have a button that can announce changes. | Only this one has a list item that can be selected, and has an icon in a button and room for content in a list item. Only A11yDrawer has a button in a region and text in a region. Not found in this one: what it is for. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both have text that can control another part, have a region that can show content, and have a button that can announce changes and show that it is busy. | Only this one has a list item that can be selected, and has an icon in a button and room for content in a list item. Only A11yAlertDialog has a button in a region and text in a region. Not found in this one: what it is for. |
| [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md) | spark | React | 68.5 | Both have a list item that can be selected and carry a label, have a list that can show content, and have a button that can announce changes. | Only this one can carry a description, and has text that can control another part and take focus. Only DropdownWithAdjacentButtons has an icon in text. Not found in either: what it is for. |
| [DialogForm](spark-dialogform.md) | spark | React | 67.5 | Both have a list item that can be selected and carry a label, have text that can control another part, and have a dialog that can show content. | Only DialogForm has a text field that can work in a form, be required and be marked invalid. Not found in either: what it is for. |
| [DrawerForm](spark-drawerform.md) | spark | React | 67.5 | Both have a list item that can be selected and carry a label, have text that can control another part, and have a dialog that can show content. | Only DrawerForm has a text field that can work in a form, be required and be marked invalid. Not found in either: what it is for. |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | spark | React | 67.9 | Both have a list item that can be selected and carry a label, have text that can control another part, and have a dialog that can show content. | Only ComboboxWithinDialog has a list that can show that it is busy, and has a text field that can be pressed and be marked invalid. Not found in either: what it is for. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both have text that can control another part, have a dialog that can show content, have a region that can show content, and have a button that can announce changes. | Only this one has a list item that can be selected, and has an icon in a button and room for content in a list item. Only A11yDialog has a text field that can work in a form, be required and be marked invalid. Not found in this one: what it is for. |
| [DropdownField](spark-dropdownfield.md) | spark | React | 52.9 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one has text that can control another part, and has a button that can announce changes and show that it is busy. Not found in either: what it is for. |
