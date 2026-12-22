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
rhodist version: source-28849daf2d67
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

- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue, value, onValueChange, name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 418.9 KB of code from outside its repository, most of it from downshift, @floating-ui/core, prop-types. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
