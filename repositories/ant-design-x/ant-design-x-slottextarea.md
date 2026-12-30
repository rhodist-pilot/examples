---
name: SlotTextArea
repository: ant-design/x
source: es/sender/components/SlotTextArea.js
framework: React
written or installed: installed
owner: none
score: 70.31
findings:
  - component description
  - composed content
  - few runtime dependencies
  - form integration
  - import hygiene
  - no direct markup
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SlotTextArea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SlotTextArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["SlotTextArea"]{0.8636, 1.0000, 1.0000, 0.0000, 0.5000, 0.5392, 1.0000, 1.0000, 0.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 121.6 KB of code from outside its repository, mostly from @ant-design/cssinjs, stylis, @ant-design/fast-color. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 62.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 144 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 759 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SlotTextArea.js:288`: Do not use `new Array(singleArgument)`.
  - `SlotTextArea.js:782`: React Hook useEffect has missing dependencies: 'triggerValueChange', 'skill', 'insertSkill', and 'initRenderSlot'
  - `SlotTextArea.js:788`: React Hook useEffect has a missing dependency: 'insertSkill'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Security

- **HTML written directly.** The component writes HTML directly, skipping its framework's safety checks. Let the framework write the content. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SlotTextArea"] --> u0["Sender"]
```

**Components built on SlotTextArea**

- [Sender](ant-design-x-sender.md)

## Similarity

```mermaid
quadrantChart
    title SlotTextArea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SlotTextArea: [0.93, 0.50] radius: 8, color: #1a7f37
    NzInputOtp: [0.66, 0.50]
    InputField: [0.51, 0.70]
    NumberFieldInput: [0.50, 0.65]
    Stepper.Input: [0.50, 0.58]
    Input: [0.49, 0.66]
    FieldControl: [0.49, 0.73]
    PasswordToggleFieldInput: [0.48, 0.58]
    TextField: [0.48, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzInputOtp](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputotp.md) | ng-zorro-antd | Angular | 70.0 | Both are text fields. Both have a text field that can react to pasting, respond to keys, react to focus and change a value. | Only this one can appear elsewhere on the page, and has a text field that can show content and take focus. Only NzInputOtp has a text field that can limit its length. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can respond to keys, react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting, show content and take focus. Only InputField has a text field that can carry a label, ask for a kind of keyboard and be read-only. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can react to pasting, respond to keys, react to focus and change a value. | Only this one can appear elsewhere on the page, and has a text field that can show content and take focus. Only NumberFieldInput has a text field that can carry a label, be required and be marked invalid. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can react to pasting, respond to keys, react to focus and change a value. | Only this one can appear elsewhere on the page, and has a text field that can show content and take focus. Only Stepper.Input has a text field that can carry a label, be required and be marked invalid. |
| [Input](../mui-base-ui/base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field that can respond to keys, react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting, show content and take focus. Only Input has a text field that can carry a label, work in a form and take focus when shown. |
| [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field that can respond to keys, react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting, show content and take focus. Only FieldControl has a text field that can carry a label, work in a form and take focus when shown. |
| [PasswordToggleFieldInput](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldinput.md) | @radix-ui/react-password-toggle-field | React | 74.9 | Both are text fields. Both have a text field that can react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting, show content and respond to keys. Only PasswordToggleFieldInput has a text field that can suggest entries. |
| [TextField](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 81.7 | Both are text fields. Both have a text field that can react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting, show content and respond to keys. Only TextField has a text field that can ask for a kind of keyboard. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
