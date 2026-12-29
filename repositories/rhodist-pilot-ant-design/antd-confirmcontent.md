---
name: ConfirmContent
repository: rhodist-pilot/ant-design
source: components/modal/ConfirmDialog.tsx
framework: React
written or installed: written
owner: none
score: 71.04
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ConfirmContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfirmContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ConfirmContent"]{1.0000, 0.4063, 0.2367, 0.8769, 0.5000, 0.8042, 1.0000, 0.7500, 0.1000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 45 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, afterClose, close, autoFocusButton, rootPrefixCls, iconPrefixCls, locale, className, rootClassName, open, title, content, onOk, onCancel, okButtonProps, cancelButtonProps, centered, width, okText, okType, cancelText, icon, maskClosable, mask, zIndex, okCancel, style, wrapClassName, maskStyle, type, keyboard, getContainer, transitionName, maskTransitionName, direction, bodyStyle, closeIcon, footer, modalRender, focusTriggerAfterClose, focusable, closable, classNames, styles, confirmPrefixCls, contentClassName, contentStyle. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 51 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: afterClose (event), close (event), title (slot), content (slot), okText (slot), cancelText (slot), icon (slot), closeIcon (slot), modalRender (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 211.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 30.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 484.0 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CancelBtn"] --> c["ConfirmContent"]
  p1["CheckCircleFilled"] --> c
  p2["CloseCircleFilled"] --> c
  p3["Confirm"] --> c
  p4["ExclamationCircleFilled"] --> c
  p5["InfoCircleFilled"] --> c
  p6["ModalContextProvider"] --> c
  p7["OkBtn"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ConfirmContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfirmContent: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.72, 0.73]
    Input.Search: [0.71, 0.59]
    ActionButton · ant-design/x: [0.70, 0.60]
    ActionButton · antd: [0.70, 0.64]
    ClearButton: [0.70, 0.58]
    ConfirmCancelBtn: [0.70, 0.38]
    ConfirmOkBtn: [0.70, 0.38]
    Footer: [0.70, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](antd-button.md) | antd | React | 84.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text. Not found in this one: what it is for. |
| [Input.Search](antd-input-search.md) | antd | React | 76.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text. Not found in this one: what it is for. |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text. Not found in this one: what it is for. |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text. Not found in this one: what it is for. |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text. Not found in this one: what it is for. |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text. Not found in this one: what it is for. |
| [Footer](antd-footer.md) | antd | React | 73.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
