---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/transitions/component-examples/modal.tsx
framework: React
written or installed: written
owner: none
score: 48.95
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - focus management
  - form integration
  - no known vulnerabilities
  - pluralization
  - small dependency tree
  - state coverage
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

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Home"]{0.9355, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0889, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 8 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Transition"] --> c["Home"]
  p1["Transition.Child"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTransferList: [0.43, 0.87]
    NzTimePicker: [0.40, 0.87]
    TextFieldConfigurationItemView: [0.38, 0.97]
    RangeFields: [0.37, 0.63]
    TextFieldWithDropdown: [0.37, 0.65]
    Editable: [0.37, 0.92]
    Input.TextArea: [0.37, 0.93]
    TextArea: [0.37, 0.95]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTransferList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 71.4 | Both are text fields. Both have a list item that can show content, and have a text field that can show a hint, change a value and hold a value. | Only this one has a dialog that can hold focus until dismissed and carry a label, and has a heading in a list. Only NzTransferList has a list item that can be pressed, has a text field that can be disabled, and has a button that can take focus. |
| [NzTimePicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both are text fields. Both have a text field that can show a hint, change a value and hold a value, and have a button that can be pressed. | Only this one has a dialog that can hold focus until dismissed and carry a label, and has an icon that can draw a picture. Only NzTimePicker has a list item that can be pressed, and has a text field that can suggest entries and respond to keys. |
| [TextFieldConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-textfieldconfigurationitemview.md) | SparkDemo | SwiftUI | 80.0 | Both are text fields. Both can appear only sometimes, and have a text field that can show a hint, change a value and hold a value. | Only this one has a dialog that can hold focus until dismissed and carry a label, and has a list item that can show content. Only TextFieldConfigurationItemView has a text field that can ask for a kind of keyboard. |
| [RangeFields](../rhodist-pilot-spark-android/spark-catalog-rangefields.md) | spark-catalog | Jetpack Compose | 56.7 | Both are text fields. Both have a text field that can show a hint, change a value and hold a value. | Only this one has a dialog that can hold focus until dismissed and carry a label, and has a list item that can show content. Only RangeFields has a text field that can ask for a kind of keyboard. |
| [TextFieldWithDropdown](../rhodist-pilot-spark-android/spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both are text fields. Both can carry a label, have a text field that can change a value and hold a value, and have a button that can be pressed. | Only this one has a dialog that can hold focus until dismissed and carry a label, and has a list item that can show content. Only TextFieldWithDropdown has an image that can show an image or media and carry a label, and has a button in a text field. |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 73.9 | Both are text fields. Both can carry a label, have a text field that can change a value and hold a value, and have a button that can be pressed. | Only this one has a dialog that can hold focus until dismissed and carry a label, and has a text field that can show a hint. Only Editable has a text field that can show content and be disabled, and has a button that can take focus. |
| [Input.TextArea](../rhodist-pilot-ant-design/antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both can carry a label, have a text field that can change a value and hold a value, and have a button that can be pressed. | Only this one has a dialog that can hold focus until dismissed and carry a label, and has a text field that can show a hint. Only Input.TextArea has a text field that can show content and be disabled, and has a button that can take focus. |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both can carry a label, have a text field that can change a value and hold a value, and have a button that can be pressed. | Only this one has a dialog that can hold focus until dismissed and carry a label, and has a text field that can show a hint. Only TextArea has a text field that can show content and be disabled, and has a button that can take focus. |
