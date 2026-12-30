---
name: DropdownField
repository: rhodist-pilot/spark-web
source: e2e/components/form/fields/DropdownField.tsx
framework: React
written or installed: written
owner: none
score: 52.87
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - license compatibility
  - null tolerance
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DropdownField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownField
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DropdownField"]{1.0000, 0.7619, 0.0714, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 7 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: defaultValue, value, onValueChange, name. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 418.9 KB of code from outside its repository, mostly from downshift, @floating-ui/core, prop-types. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Dropdown"] --> c["DropdownField"]
  p1["Dropdown.Item"] --> c
  p2["Dropdown.Items"] --> c
  p3["Dropdown.Popover"] --> c
  p4["Dropdown.Trigger"] --> c
  p5["Dropdown.Value"] --> c
  p6["FormField"] --> c
  p7["FormField.ErrorMessage"] --> c
  p8["FormField.Label"] --> c
  c --> u0["DialogForm"]
  c --> u1["DrawerForm"]
```

**Components built on DropdownField**

- [DialogForm](spark-dialogform.md)
- [DrawerForm](spark-drawerform.md)

## Similarity

```mermaid
quadrantChart
    title DropdownField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownField: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMultipleField: [0.65, 0.49]
    A11yDropdown: [0.60, 0.61]
    DropdownWithAdjacentButtons: [0.48, 0.76]
    DropdownWithinDialog: [0.36, 0.75]
    CalendarFooter: [0.34, 0.97]
    Combobox.Item: [0.33, 0.95]
    Dropdown.Item: [0.32, 0.94]
    ListItem: [0.31, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownMultipleField](spark-dropdownmultiplefield.md) | spark | React | 52.1 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only DropdownMultipleField has text in a list and an icon in text. Not found in either: what it is for. |
| [A11yDropdown](spark-a11ydropdown.md) | spark | React | 59.7 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one has a list, a button and text. Only A11yDropdown has a list in a region, a button in a region and text in a region. Not found in this one: what it is for. |
| [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md) | spark | React | 68.5 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only DropdownWithAdjacentButtons can be hidden, and has a button that can announce changes and show that it is busy. Not found in either: what it is for. |
| [DropdownWithinDialog](spark-dropdownwithindialog.md) | spark | React | 68.0 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only DropdownWithinDialog has text that can control another part, and has a button that can announce changes and show that it is busy. Not found in either: what it is for. |
| [CalendarFooter](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-calendarfooter.md) | ng-zorro-antd | Angular | 82.2 | Both can carry a label, have a list that can show content, and have a button that can be disabled and be pressed. | Only this one has a list item that can be selected and carry a label, and has an icon in a button. Only CalendarFooter has a button in a list item. Not found in either: what it is for. |
| [Combobox.Item](spark-ui-components-combobox-item.md) | @spark-ui/components | React | 79.6 | Both have a list item that can be selected, carry a label and show content, and have room for content in a list item. | Only this one has a list that can show content, and has a button that can be disabled and be pressed. Not found in this one: what it is for. |
| [Dropdown.Item](spark-ui-components-dropdown-item.md) | @spark-ui/components | React | 79.1 | Both have a list item that can be selected, carry a label and show content, and have room for content in a list item. | Only this one has a list that can show content, and has a button that can be disabled and be pressed. Not found in this one: what it is for. |
| [ListItem](../rhodist-pilot-ant-design/antd-components-transfer-listitem-listitem.md) | antd | React | 81.8 | Both have a list item that can carry a label, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can be selected, and has an icon in a button and room for content in a list item. Only ListItem has text that can react to hover and be pressed, and has a button in a list item. Not found in this one: what it is for. |
