---
name: InputNumber
repository: react-component/input-number
source: es/InputNumber.js
framework: React
written or installed: installed
author: tsjxyz@gmail.com
score: 74.62
findings:
  - component description
  - composed content
  - few inputs
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - translatable text
  - tree shakability
very similar components: none
component version: 1.8.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# InputNumber

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InputNumber
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["InputNumber"]{1.0000, 1.0000, 0.7449, 0.0000, 0.6667, 0.6986, 1.0000, 0.8571, 0.5250, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: displayName, mode, prefixCls, className, style, classNames, styles, min, max, step, defaultValue, value, disabled, readOnly, upHandler, downHandler, keyboard, changeOnWheel, controls, prefix, suffix, allowClear, stringMode, parser, formatter, precision, decimalSeparator, onChange, onClear, onInput, onPressEnter, onStep, onMouseDown, onClick, onMouseUp, onMouseLeave, onMouseMove, onMouseEnter, onMouseOut, changeOnBlur. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 19 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 49.9 KB of code from outside its repository, mostly from @rc-component/util, @rc-component/mini-decimal, @babel/runtime. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 107 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 485 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `InputNumber.js:1`: '\_extends' is a function.
  - `InputNumber.js:208`: React Hook useMemo has unnecessary dependency: precision
  - `InputNumber.js:209`: React Hook useMemo has unnecessary dependency: precision
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["StepHandler"] --> c["InputNumber"]
```

## Similarity

```mermaid
quadrantChart
    title InputNumber
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InputNumber: [0.93, 0.50] radius: 8, color: #1a7f37
    NzInputNumber: [0.59, 0.46]
    WaNumberInput: [0.53, 0.53]
    NumberFieldRoot: [0.49, 0.75]
    StepperConfigurationItemView: [0.45, 0.53]
    Stepper: [0.41, 0.63]
    NzColorFormat: [0.35, 0.43]
    PopoverDemoTransition: [0.33, 0.23]
    NzColorPicker: [0.32, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzInputNumber](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) | ng-zorro-antd | Angular | 72.3 | Both are number fields. Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | Only this one can react to focus, and has a button that can take focus and carry a label. Only NzInputNumber has a number field that can scroll and show a hint, and has text that can show content. |
| [WaNumberInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberinput.md) | @awesome.me/webawesome | Lit | 76.5 | Both are number fields. Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | Only this one can react to focus and react to hover, and has a button that can respond to keys. Only WaNumberInput has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. |
| [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) | @base-ui/react | React | 89.9 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can suggest entries, and has a button that can respond to keys and take focus. Only NumberFieldRoot has a number field that can be hidden, take focus and work in a form. Not found in NumberFieldRoot: what it is made of. |
| [StepperConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-stepperconfigurationitemview.md) | SparkDemo | SwiftUI | 76.7 | Both are number fields. Both have a number field that can move in steps, keep a value within limits, change a value and hold a value. | Only this one has a number field that can suggest entries, be disabled and be read-only. |
| [Stepper](../rhodist-pilot-spark-web/spark-ui-components-stepper.md) | @spark-ui/components | React | 82.7 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can suggest entries, and has a button that can respond to keys and take focus. Only Stepper has a number field that can be hidden, take focus and work in a form. |
| [NzColorFormat](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcolorformat.md) | ng-zorro-antd | Angular | 70.3 | Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | This one is a number field and NzColorFormat is a text field. Only this one can react to focus. Only NzColorFormat has a number field that can scroll and show a hint, and has a text field that can suggest entries. |
| [PopoverDemoTransition](../rhodist-pilot-bits-ui/docs-popoverdemotransition.md) | docs | Svelte | 58.3 | Both are number fields. Both can appear only sometimes, and have a number field that can change a value and hold a value. | Only this one has a number field that can suggest entries, be disabled and be read-only. Only PopoverDemoTransition has text that can be hidden. |
| [NzColorPicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcolorpicker.md) | ng-zorro-antd | Angular | 66.5 | Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | Only this one can react to focus. Only NzColorPicker has a number field that can scroll and show a hint, and has a text field that can suggest entries. Not found in NzColorPicker: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
