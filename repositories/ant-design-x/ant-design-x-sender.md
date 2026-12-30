---
name: Sender
repository: ant-design/x
source: es/sender/Sender.js
framework: React
written or installed: installed
owner: none
score: 74.53
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Sender

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Sender
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Sender"]{1.0000, 1.0000, 0.7671, 0.0000, 0.5000, 0.6667, 1.0000, 1.0000, 0.4194, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, defaultValue, value, loading, readOnly, submitType, disabled, slotConfig, onSubmit, onChange, onCancel, onKeyDown, onPaste, onPasteFile, components, classNames, styles, rootClassName, style, className, allowSpeech, prefix, footer, suffix, header, autoSize, skill, onKeyUp, placeholder, onFocus, onBlur. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 18 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 104.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 235.5 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 30 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Sender.js:219`: React hook useMemo depends on `triggerSend`, which changes every render
  - `Sender.js:219`: React hook useMemo depends on `triggerValueChange`, which changes every render
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input count.** The component takes 31 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ActionButtonContext.Provider"] --> c["Sender"]
  p1["Flex"] --> c
  p2["LoadingButton"] --> c
  p3["SendButton"] --> c
  p4["SenderContext.Provider"] --> c
  p5["SendHeaderContext.Provider"] --> c
  p6["SlotTextArea"] --> c
  p7["SpeechButton"] --> c
  p8["TextArea"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Sender
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Sender: [0.93, 0.50] radius: 8, color: #1a7f37
    Input.Search: [0.41, 0.53]
    ActionButton · ant-design/x: [0.41, 0.54]
    ActionButton · antd: [0.41, 0.58]
    ClearButton: [0.41, 0.53]
    ConfirmCancelBtn: [0.41, 0.32]
    ConfirmContent: [0.41, 0.46]
    ConfirmOkBtn: [0.41, 0.32]
    Footer: [0.41, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Input.Search](../rhodist-pilot-ant-design/antd-input-search.md) | antd | React | 76.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in either: what it is for. |
| [ActionButton · @ant-design/x](ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in this one: what it is for. |
| [ActionButton · antd](../rhodist-pilot-ant-design/antd-actionbutton.md) | antd | React | 79.2 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in this one: what it is for. |
| [ClearButton](ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in this one: what it is for. |
| [ConfirmCancelBtn](../rhodist-pilot-ant-design/antd-confirmcancelbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in this one: what it is for. |
| [ConfirmContent](../rhodist-pilot-ant-design/antd-confirmcontent.md) | antd | React | 72.2 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in either: what it is for. |
| [ConfirmOkBtn](../rhodist-pilot-ant-design/antd-confirmokbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in this one: what it is for. |
| [Footer](../rhodist-pilot-ant-design/antd-footer.md) | antd | React | 73.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
