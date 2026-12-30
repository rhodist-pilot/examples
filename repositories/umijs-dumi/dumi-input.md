---
name: Input
repository: umijs/dumi
source: theme-default/slots/SearchBar/Input.js
framework: React
written or installed: installed
owner: none
score: 76.75
findings:
  - component description
  - composed content
  - few runtime dependencies
  - form integration
  - input documentation
  - style overrides
  - tree shakability
very similar components: none
component version: 2.4.59
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Input

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Input"]{1.0000, 1.0000, 1.0000, 0.0000, 0.1667, 1.0000, 1.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onChange. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 68 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 432.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 61.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input · dumi: [0.93, 0.50] radius: 8, color: #1a7f37
    Searchbar: [0.52, 0.34]
    NzInputOtp: [0.48, 0.39]
    SlotTextArea: [0.47, 0.39]
    FieldControl: [0.45, 0.62]
    Input · base-ui/react: [0.45, 0.55]
    InputField: [0.45, 0.59]
    RangeFields: [0.45, 0.17]
    PinInput: [0.45, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Searchbar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-searchbar.md) | ng-zorro-antd | Angular | 66.9 | Both are text fields. Both have a text field that can react to focus and show a hint. | Only this one has a text field that can react to hover, respond to keys and change a value. |
| [NzInputOtp](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputotp.md) | ng-zorro-antd | Angular | 70.0 | Both are text fields. Both have a text field that can respond to keys, react to focus and change a value. | Only this one has a text field that can react to hover and show a hint. Only NzInputOtp has a text field that can react to pasting, limit its length and hold a value. |
| [SlotTextArea](../ant-design-x/ant-design-x-slottextarea.md) | @ant-design/x | React | 70.3 | Both are text fields. Both have a text field that can respond to keys, react to focus and change a value. | Only this one has a text field that can react to hover and show a hint. Only SlotTextArea has a text field that can react to pasting, show content and take focus. |
| [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field that can respond to keys, react to focus and change a value. | Only this one has a text field that can react to hover and show a hint. Only FieldControl has a text field that can carry a label, work in a form and take focus when shown. |
| [Input · @base-ui/react](../mui-base-ui/base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field that can respond to keys, react to focus and change a value. | Only this one has a text field that can react to hover and show a hint. Only Input · @base-ui/react has a text field that can carry a label, work in a form and take focus when shown. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can respond to keys, react to focus and change a value. | Only this one has a text field that can react to hover and show a hint. Only InputField has a text field that can carry a label, ask for a kind of keyboard and be read-only. |
| [RangeFields](../rhodist-pilot-spark-android/spark-catalog-rangefields.md) | spark-catalog | Jetpack Compose | 56.7 | Both are text fields. Both have a text field that can show a hint and change a value. | Only this one has a text field that can react to hover, respond to keys and react to focus. Only RangeFields has a text field that can ask for a kind of keyboard and hold a value. |
| [PinInput](../rhodist-pilot-bits-ui/bits-ui-pininput.md) | bits-ui | Svelte | 71.9 | Both are text fields. Both have a text field that can react to hover, respond to keys, react to focus and change a value. | Only this one has a text field that can show a hint. Only PinInput has a text field that can check a pattern, react to pasting and ask for a kind of keyboard. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
