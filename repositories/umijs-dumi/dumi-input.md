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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onChange. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 68 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 432533 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 61155 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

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
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
