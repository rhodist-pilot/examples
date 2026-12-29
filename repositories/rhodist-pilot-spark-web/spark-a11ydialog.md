---
name: A11yDialog
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Dialog.tsx
framework: React
written or installed: written
owner: none
score: 59.66
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# A11yDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yDialog"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 4 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 326.3 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, use-sync-external-store. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["A11yDialog"]
  p1["Dialog"] --> c
  p2["Dialog.Body"] --> c
  p3["Dialog.CloseButton"] --> c
  p4["Dialog.Content"] --> c
  p5["Dialog.Footer"] --> c
  p6["Dialog.Header"] --> c
  p7["Dialog.Overlay"] --> c
  p8["Dialog.Portal"] --> c
  p9["Dialog.Title"] --> c
  p10["4 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yInput: [0.66, 0.50]
    A11yDrawer: [0.60, 0.50]
    DialogForm: [0.59, 0.63]
    DrawerForm: [0.59, 0.63]
    A11yAlertDialog: [0.58, 0.50]
    A11yCombobox: [0.53, 0.50]
    A11yTextarea: [0.49, 0.55]
    ComboboxWithinDialog: [0.45, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yInput](spark-a11yinput.md) | spark | React | 59.7 | Both are regions. Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has text that can control another part, has a dialog that can show content, and has a region that can show content. Only A11yInput has a button that can take focus, and has an icon in a button and text in a button. |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both have text that can control another part, have a dialog that can show content, have a region that can show content, and have a button that can announce changes. | Only this one has a text field that can work in a form, be required and be marked invalid. |
| [DialogForm](spark-dialogform.md) | spark | React | 67.5 | Both have a text field that can work in a form, be required and carry a description, and have text that can control another part. | Only this one has a form in a region, a button in a region and text in a region. Only DialogForm has a list item that can be selected, and has a list in a form and a button in a form. Not found in DialogForm: what it is for. |
| [DrawerForm](spark-drawerform.md) | spark | React | 67.5 | Both have a text field that can work in a form, be required and carry a description, and have text that can control another part. | Only this one has a form in a region, a button in a region and text in a region. Only DrawerForm has a list item that can be selected, and has a list in a form and a button in a form. Not found in DrawerForm: what it is for. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both have text that can control another part, have a region that can show content, and have a button that can announce changes and show that it is busy. | Only this one has a text field that can work in a form, be required and be marked invalid. |
| [A11yCombobox](spark-a11ycombobox.md) | spark | React | 59.7 | Both are regions. Both have a text field that can carry a description, be marked invalid and respond to keys, and have a button that can announce changes. | Only this one has a text field that can work in a form and be required, and has text that can control another part. Only A11yCombobox has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. |
| [A11yTextarea](spark-a11ytextarea.md) | spark | React | 62.4 | Both are regions. Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has text that can control another part, has a dialog that can show content, and has a region that can show content. Only A11yTextarea has a text field that can set how many lines it shows, and has an icon that can draw a picture. |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | spark | React | 67.9 | Both have text that can control another part, have a text field that can carry a description and be marked invalid, and have a dialog that can show content. | Only this one has a text field that can work in a form and be required, and has a form in a region. Only ComboboxWithinDialog has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. Not found in ComboboxWithinDialog: what it is for. |
