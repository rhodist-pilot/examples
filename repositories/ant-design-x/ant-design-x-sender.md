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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, defaultValue, value, loading, readOnly, submitType, disabled, slotConfig, onSubmit, onChange, onCancel, onKeyDown, onPaste, onPasteFile, components, classNames, styles, rootClassName, style, className, allowSpeech, prefix, footer, suffix, header, autoSize, skill, onKeyUp, placeholder, onFocus, onBlur. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 18 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 104320 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 235.5 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15803 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 30. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `Sender.js:219`: React hook useMemo depends on `triggerSend`, which changes every render
  - `Sender.js:219`: React hook useMemo depends on `triggerValueChange`, which changes every render
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input count.** The component takes 31 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    ConfirmContent: [0.41, 0.44]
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
| [ConfirmContent](../rhodist-pilot-ant-design/antd-confirmcontent.md) | antd | React | 71.0 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in either: what it is for. |
| [ConfirmOkBtn](../rhodist-pilot-ant-design/antd-confirmokbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in this one: what it is for. |
| [Footer](../rhodist-pilot-ant-design/antd-footer.md) | antd | React | 73.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has a text field that can react to pasting, respond to keys and take focus. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
