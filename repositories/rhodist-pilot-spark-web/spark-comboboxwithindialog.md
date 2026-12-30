---
name: ComboboxWithinDialog
repository: rhodist-pilot/spark-web
source: e2e/components/combobox-within-dialog/index.tsx
framework: React
written or installed: written
owner: none
score: 67.92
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

# ComboboxWithinDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxWithinDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ComboboxWithinDialog"]{1.0000, 1.0000, 0.5000, 0.1000, 0.7692, 0.4286, 0.9167, 0.6486, 0.0909, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 10 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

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
  p0["Button"] --> c["ComboboxWithinDialog"]
  p1["Combobox"] --> c
  p2["Combobox.ClearButton"] --> c
  p3["Combobox.Disclosure"] --> c
  p4["Combobox.Empty"] --> c
  p5["Combobox.Input"] --> c
  p6["Combobox.Item"] --> c
  p7["Combobox.Items"] --> c
  p8["Combobox.Popover"] --> c
  p9["Combobox.Trigger"] --> c
  p10["11 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ComboboxWithinDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxWithinDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yCombobox: [0.62, 0.36]
    DialogForm: [0.55, 0.49]
    DrawerForm: [0.55, 0.49]
    DropdownWithinDialog: [0.47, 0.50]
    A11yDialog: [0.45, 0.36]
    WaTagInput: [0.37, 0.64]
    A11yDrawer: [0.35, 0.36]
    NzTimePicker: [0.34, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yCombobox](spark-a11ycombobox.md) | spark | React | 59.7 | Both have a list that can show that it is busy, have a text field that can be pressed, and have a list item that can be selected and carry a label. | Only this one has text that can control another part, take focus and be hidden. Only A11yCombobox has a list in a region. Not found in this one: what it is for. |
| [DialogForm](spark-dialogform.md) | spark | React | 67.5 | Both have a list item that can be selected and carry a label, have text that can control another part, and have a text field that can carry a description. | Only this one has a list that can show that it is busy, and has a text field that can be pressed and react to focus. Only DialogForm has a text field that can work in a form and be required, and has a list in a form. Not found in either: what it is for. |
| [DrawerForm](spark-drawerform.md) | spark | React | 67.5 | Both have a list item that can be selected and carry a label, have text that can control another part, and have a text field that can carry a description. | Only this one has a list that can show that it is busy, and has a text field that can be pressed and react to focus. Only DrawerForm has a text field that can work in a form and be required, and has a list in a form. Not found in either: what it is for. |
| [DropdownWithinDialog](spark-dropdownwithindialog.md) | spark | React | 68.0 | Both have a list item that can be selected and carry a label, have text that can control another part, and have a dialog that can show content. | Only this one has a list that can show that it is busy, and has a text field that can be pressed and be marked invalid. Not found in either: what it is for. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both have text that can control another part, have a text field that can carry a description and be marked invalid, and have a dialog that can show content. | Only this one has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. Only A11yDialog has a text field that can work in a form and be required, and has a form in a region. Not found in this one: what it is for. |
| [WaTagInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wataginput.md) | @awesome.me/webawesome | Lit | 76.0 | Both have a text field that can carry a description, be marked invalid and respond to keys, and have a list item that can show content. | Only this one has a list that can show that it is busy, and has a list item that can be selected and carry a label. Only WaTagInput has a list that can react to focus, and has a text field that can react to pasting and ask for a kind of keyboard. Not found in this one: what it is for. |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both have text that can control another part, have a dialog that can show content, have a region that can show content, and have a button that can announce changes. | Only this one has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. Not found in this one: what it is for. |
| [NzTimePicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both have a text field that can respond to keys, react to focus, be read-only and show a hint. | Only this one has a list that can show that it is busy, and has a list item that can be selected and carry a label. Only NzTimePicker has a text field that can suggest entries. Not found in this one: what it is for. |
