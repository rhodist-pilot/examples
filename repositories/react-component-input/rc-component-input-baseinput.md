---
name: BaseInput
repository: react-component/input
source: es/BaseInput.js
framework: React
written or installed: installed
owner: none
score: 76.06
findings:
  - component description
  - controlled uncontrolled support
  - few inputs
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - tree shakability
very similar components: none
component version: 1.4.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# BaseInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BaseInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BaseInput"]{1.0000, 1.0000, 0.5278, 0.0000, 0.6667, 0.8125, 1.0000, 1.0000, 0.3636, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, inputElement, prefixCls, className, style, disabled, focused, triggerFocus, readOnly, handleReset, onClear, hidden, dataAttrs, components, children, prefix, suffix, addonBefore, addonAfter, classes, classNames, styles, allowClear. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 14 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 23 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: inputElement (slot), triggerFocus (event), handleReset (event), prefix (slot), suffix (slot), addonBefore (slot), addonAfter (slot). _Effort: large._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 28.3 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 25. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `BaseInput.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  c["BaseInput"] --> u0["Input"]
  c --> u1["Mentions"]
  c --> u2["TextArea"]
```

**Components built on BaseInput**

- [Input](rc-component-input-input.md)
- [Mentions](../react-component-mentions/rc-component-mentions-mentions.md)
- [TextArea](rc-component-input-textarea.md)

## Similarity

```mermaid
quadrantChart
    title BaseInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BaseInput: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroupTest: [0.59, 0.42]
    CopyBtn: [0.53, 0.37]
    NzInputWrapper: [0.53, 0.48]
    DateHeader: [0.53, 0.43]
    DecadeHeader: [0.53, 0.44]
    MonthHeader: [0.53, 0.43]
    QuarterHeader: [0.53, 0.43]
    YearHeader: [0.53, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioGroupTest](../rhodist-pilot-bits-ui/tests-radiogrouptest.md) | tests | Svelte | 71.1 | Both have a button that can take focus, carry a label, show content and be pressed. | Only this one has a button in text. Only RadioGroupTest has a button in a main. Not found in this one: what it is for. |
| [CopyBtn](../rhodist-pilot-ant-design/antd-copybtn.md) | antd | React | 68.1 | Both have a button that can take focus, carry a label and be pressed, and have text that can show content. | Only this one has a button that can show content, and has a button in text. Not found in this one: what it is for. |
| [NzInputWrapper](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both have a button that can take focus, show content and be pressed, and have text that can show content. | Only this one has a button that can carry a label. Not found in either: what it is for. |
| [DateHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-dateheader.md) | ng-zorro-antd | Angular | 72.0 | Both have a button that can take focus, carry a label, show content and be pressed. | Only this one can appear only sometimes, has text that can show content, and has a button in text. Not found in either: what it is for. |
| [DecadeHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-decadeheader.md) | ng-zorro-antd | Angular | 72.6 | Both have a button that can take focus, carry a label, show content and be pressed. | Only this one can appear only sometimes, has text that can show content, and has a button in text. Not found in either: what it is for. |
| [MonthHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-monthheader.md) | ng-zorro-antd | Angular | 72.0 | Both have a button that can take focus, carry a label, show content and be pressed. | Only this one can appear only sometimes, has text that can show content, and has a button in text. Not found in either: what it is for. |
| [QuarterHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-quarterheader.md) | ng-zorro-antd | Angular | 72.0 | Both have a button that can take focus, carry a label, show content and be pressed. | Only this one can appear only sometimes, has text that can show content, and has a button in text. Not found in either: what it is for. |
| [YearHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-yearheader.md) | ng-zorro-antd | Angular | 72.6 | Both have a button that can take focus, carry a label, show content and be pressed. | Only this one can appear only sometimes, has text that can show content, and has a button in text. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
