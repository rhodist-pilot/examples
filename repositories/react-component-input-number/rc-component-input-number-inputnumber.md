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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: displayName, mode, prefixCls, className, style, classNames, styles, min, max, step, defaultValue, value, disabled, readOnly, upHandler, downHandler, keyboard, changeOnWheel, controls, prefix, suffix, allowClear, stringMode, parser, formatter, precision, decimalSeparator, onChange, onClear, onInput, onPressEnter, onStep, onMouseDown, onClick, onMouseUp, onMouseLeave, onMouseMove, onMouseEnter, onMouseOut, changeOnBlur. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 19 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 49.9 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/mini-decimal, @babel/runtime. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 107. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 485 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `InputNumber.js:1`: '\_extends' is a function.
  - `InputNumber.js:208`: React Hook useMemo has unnecessary dependency: precision
  - `InputNumber.js:209`: React Hook useMemo has unnecessary dependency: precision
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
    NumberFieldRoot: [0.49, 0.73]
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
| [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) | @base-ui/react | React | 88.6 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can suggest entries, and has a button that can respond to keys and take focus. Only NumberFieldRoot has a number field that can be hidden, take focus and work in a form. Not found in NumberFieldRoot: what it is made of. |
| [StepperConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-stepperconfigurationitemview.md) | SparkDemo | SwiftUI | 76.7 | Both are number fields. Both have a number field that can move in steps, keep a value within limits, change a value and hold a value. | Only this one has a number field that can suggest entries, be disabled and be read-only. |
| [Stepper](../rhodist-pilot-spark-web/spark-ui-components-stepper.md) | @spark-ui/components | React | 82.7 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can suggest entries, and has a button that can respond to keys and take focus. Only Stepper has a number field that can be hidden, take focus and work in a form. |
| [NzColorFormat](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcolorformat.md) | ng-zorro-antd | Angular | 70.3 | Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | This one is a number field and NzColorFormat is a text field. Only this one can react to focus. Only NzColorFormat has a number field that can scroll and show a hint, and has a text field that can suggest entries. |
| [PopoverDemoTransition](../rhodist-pilot-bits-ui/docs-popoverdemotransition.md) | docs | Svelte | 58.3 | Both are number fields. Both can appear only sometimes, and have a number field that can change a value and hold a value. | Only this one has a number field that can suggest entries, be disabled and be read-only. Only PopoverDemoTransition has text that can be hidden. |
| [NzColorPicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcolorpicker.md) | ng-zorro-antd | Angular | 66.5 | Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | Only this one can react to focus. Only NzColorPicker has a number field that can scroll and show a hint, and has a text field that can suggest entries. Not found in NzColorPicker: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
