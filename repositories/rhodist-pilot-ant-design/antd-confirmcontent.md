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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 45 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, afterClose, close, autoFocusButton, rootPrefixCls, iconPrefixCls, locale, className, rootClassName, open, title, content, onOk, onCancel, okButtonProps, cancelButtonProps, centered, width, okText, okType, cancelText, icon, maskClosable, mask, zIndex, okCancel, style, wrapClassName, maskStyle, type, keyboard, getContainer, transitionName, maskTransitionName, direction, bodyStyle, closeIcon, footer, modalRender, focusTriggerAfterClose, focusable, closable, classNames, styles, confirmPrefixCls, contentClassName, contentStyle. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 51 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: afterClose (event), close (event), title (slot), content (slot), okText (slot), cancelText (slot), icon (slot), closeIcon (slot), modalRender (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 211164 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 30549 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 484.0 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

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
