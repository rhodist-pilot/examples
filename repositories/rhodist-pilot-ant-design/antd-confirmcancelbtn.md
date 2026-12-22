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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: autoFocusButton, cancelTextLocale, mergedOkCancel, onClose, close, rootPrefixCls, onCancel, cancelButtonProps. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 131759 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 454.1 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20310 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: cancelTextLocale (slot), close (event). _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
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
