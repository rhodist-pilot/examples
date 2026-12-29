---
name: FormFieldDynamicUIView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Components/Components/FormField/Integration/FormFieldComponentUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 72.12
findings:
  - component description
  - edge case coverage
  - interaction tests
  - keyboard operability
  - no dead code
  - semantic elements
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# FormFieldDynamicUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormFieldDynamicUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["FormFieldDynamicUIView"]{0.3333, 1.0000, 1.0000, 0.4000, 0.7077, 1.0000, 0.9667, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Unused code.** The component contains 1 piece of code that can never run or that nothing uses. Remove it. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title FormFieldDynamicUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormFieldDynamicUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldWithButton: [0.17, 0.18]
    ReactSwitch: [0.16, 0.53]
    SvelteSwitch: [0.16, 0.59]
    TextFieldAddonsUIView: [0.15, 0.52]
    NzCheckList: [0.12, 0.47]
    NzCheckListContent: [0.12, 0.48]
    Checkbox · material3: [0.11, 0.69]
    Checkbox · spark: [0.11, 0.84]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldWithButton](../rhodist-pilot-spark-android/spark-catalog-textfieldwithbutton.md) | spark-catalog | Jetpack Compose | 52.8 | Both can change a value and be pressed. | Only this one can show content. Only TextFieldWithButton has a text field that can hold a value, and has a button in a text field. Not found in this one: what it is for. |
| [ReactSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-reactswitch.md) | @fixture/feature-stated-role | React | 73.9 | Both can change a value, be pressed and show content. | Only ReactSwitch has a switch that can be on or off. Not found in this one: what it is for. |
| [SvelteSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-svelteswitch.md) | @fixture/feature-stated-role | Svelte | 77.6 | Both can change a value, be pressed and show content. | Only SvelteSwitch has a switch that can be on or off, and has room for content in a switch. Not found in this one: what it is for. |
| [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) | Spark | UIKit | 73.5 | Both can change a value and be pressed. | Only this one can show content. Only TextFieldAddonsUIView can be hidden, has a text field that can hold a value, and has a text field in a button. Not found in this one: what it is for. |
| [NzCheckList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzchecklist.md) | ng-zorro-antd | Angular | 70.2 | Both can change a value, be pressed and show content. | Only NzCheckList can appear only sometimes, has text that can hold a value, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NzCheckListContent](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.0 | Both can change a value, be pressed and show content. | Only NzCheckListContent can appear only sometimes, has text that can hold a value, and has an icon that can draw a picture. Not found in either: what it is for. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both can change a value and be pressed. | Only this one can show content. Only Checkbox · material3 has a checkbox that can be disabled and be on or off. Not found in this one: what it is for. |
| [Checkbox · spark](../rhodist-pilot-spark-android/spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both can change a value and be pressed. | Only this one can show content. Only Checkbox · spark has a checkbox that can be disabled and be on or off. Not found in this one: what it is for. |
