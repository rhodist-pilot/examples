---
name: Alert
repository: rhodist-pilot/known-components
source: feature-vue-jsx/src/Alert/Alert.tsx
framework: Vue
written or installed: written
owner: none
score: 88.16
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - interaction tests
  - typed inputs
  - visual regression baseline
very similar components: none
component version: 2.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Alert

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Alert
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Alert"]{1.0000, 1.0000, 0.9167, 0.8125, 0.3077, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: tone. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Alert
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Alert · fixture/feature-vue-jsx: [0.93, 0.50] radius: 8, color: #1a7f37
    Chip: [0.41, 0.37]
    Alert · antd: [0.37, 0.42]
    Alert.ErrorBoundary: [0.37, 0.03]
    PaginationPage: [0.32, 0.21]
    ColorPicker: [0.32, 0.39]
    ColorTrigger: [0.30, 0.08]
    SelectDemoCustomValue: [0.30, 0.03]
    ColorPickerPanel: [0.30, 0.17]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Chip](fixture-feature-npm-peers-chip.md) | @fixture/feature-npm-peers | React | 80.5 | Both have a button that can respond to keys, carry a label and be pressed, and have text that can show content. | This one is an alert and Chip is text. Only this one has an alert that can announce changes, and has a button in an alert and text in an alert. Only Chip has a button in text. |
| [Alert · antd](../rhodist-pilot-ant-design/antd-alert.md) | antd | React | 83.4 | Both are alerts. Both have a button that can be pressed, have text that can show content, and have a button in an alert and text in an alert. | Only this one has an alert that can announce changes, and has a button that can respond to keys and carry a label. Only Alert · antd has an alert that can react to hover and be pressed, and has a button that can be disabled. |
| [Alert.ErrorBoundary](../rhodist-pilot-ant-design/antd-alert-errorboundary.md) | antd | React | 60.1 | Both are alerts. Both have a button that can be pressed, have text that can show content, and have a button in an alert and text in an alert. | Only this one has an alert that can announce changes, and has a button that can respond to keys and carry a label. Only Alert.ErrorBoundary has an alert that can react to hover and be pressed, and has a button that can be disabled. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 70.8 | Both can appear only sometimes, and have a button that can respond to keys, carry a label and be pressed. | This one is an alert and PaginationPage is a button. Only this one has an alert that can announce changes, has text that can show content, and has a button in an alert. Only PaginationPage has a button that can show content, and has room for content in a button and room for content. |
| [ColorPicker](../rhodist-pilot-ant-design/antd-colorpicker.md) | antd | React | 81.6 | Both have a button that can respond to keys, carry a label and be pressed, and have text that can show content. | Only this one has an alert that can announce changes, and has a button in an alert and text in an alert. Only ColorPicker has a button that can take focus and be disabled. Not found in ColorPicker: what it is for. |
| [ColorTrigger](../rhodist-pilot-ant-design/antd-colortrigger.md) | antd | React | 63.1 | Both have a button that can respond to keys, carry a label and be pressed, and have text that can show content. | Only this one has an alert that can announce changes, and has a button in an alert and text in an alert. Only ColorTrigger has a button that can take focus and be disabled. Not found in ColorTrigger: what it is for. |
| [SelectDemoCustomValue](../rhodist-pilot-bits-ui/docs-selectdemocustomvalue.md) | docs | Svelte | 59.5 | Both have a button that can respond to keys, carry a label and be pressed, and have text that can show content. | Only this one has an alert that can announce changes, and has a button in an alert and text in an alert. Only SelectDemoCustomValue has a button that can take focus and be disabled. Not found in SelectDemoCustomValue: what it is for. |
| [ColorPickerPanel](../rhodist-pilot-ant-design/antd-colorpickerpanel.md) | antd | React | 68.6 | Both have a button that can respond to keys, carry a label and be pressed, and have text that can show content. | Only this one has an alert that can announce changes, and has a button in an alert and text in an alert. Only ColorPickerPanel has a button that can take focus and be disabled, and has text in a separator. Not found in ColorPickerPanel: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
