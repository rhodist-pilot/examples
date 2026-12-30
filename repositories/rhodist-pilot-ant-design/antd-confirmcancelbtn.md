---
name: ConfirmCancelBtn
repository: rhodist-pilot/ant-design
source: components/modal/components/ConfirmCancelBtn.tsx
framework: React
written or installed: written
owner: none
score: 63.93
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - ActionButton · @ant-design/x
  - ActionButton · antd
  - Button
  - ClearButton
  - ConfirmOkBtn
  - LoadingButton
  - NormalCancelBtn
  - NormalOkBtn
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ConfirmCancelBtn

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfirmCancelBtn
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ConfirmCancelBtn"]{1.0000, 0.6000, 0.2714, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.4000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: autoFocusButton, cancelTextLocale, mergedOkCancel, onClose, close, rootPrefixCls, onCancel, cancelButtonProps. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 131.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 454.1 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: cancelTextLocale (slot), close (event). Rename them to match. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `ConfirmCancelBtn.tsx:41`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

### Impact

```mermaid
flowchart LR
  p0["ActionButton"] --> c["ConfirmCancelBtn"]
  c --> u0["ConfirmContent"]
```

**Components built on ConfirmCancelBtn**

- [ConfirmContent](antd-confirmcontent.md)

## Similarity

```mermaid
quadrantChart
    title ConfirmCancelBtn
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfirmCancelBtn: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.88, 0.85]
    ActionButton · ant-design/x: [0.87, 0.72]
    ActionButton · antd: [0.87, 0.75]
    ClearButton: [0.87, 0.70]
    ConfirmOkBtn: [0.87, 0.50]
    LoadingButton: [0.87, 0.52]
    NormalCancelBtn: [0.87, 0.62]
    NormalOkBtn: [0.87, 0.61]
```

The most similar is Button. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](antd-button.md) | antd | React | 84.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) | @ant-design/x | React | 64.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [NormalCancelBtn](antd-normalcancelbtn.md) | antd | React | 70.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [NormalOkBtn](antd-normalokbtn.md) | antd | React | 70.3 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
