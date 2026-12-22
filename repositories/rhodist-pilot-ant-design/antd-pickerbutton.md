---
name: PickerButton
repository: rhodist-pilot/ant-design
source: components/date-picker/PickerButton.tsx
framework: React
written or installed: written
owner: none
score: 78.99
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - usage examples
  - usage guidance
very similar components:
  - ActionButton · @ant-design/x
  - ActionButton · antd
  - Button
  - ClearButton
  - ConfirmCancelBtn
  - ConfirmOkBtn
  - LoadingButton
  - NormalCancelBtn
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PickerButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PickerButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["PickerButton"]{1.0000, 1.0000, 0.6667, 0.2143, 0.8769, 0.5000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 23 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: href, htmlType, autoInsertSpace, type, color, variant, icon, iconPosition, iconPlacement, shape, size, disabled, loading, prefixCls, className, rootClassName, ghost, danger, block, children, classNames, styles, \_skipSemantic. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 128249 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 454.1 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19771 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: icon (slot). _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["PickerButton"]
```

## Similarity

```mermaid
quadrantChart
    title PickerButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PickerButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.88, 0.60]
    ActionButton · ant-design/x: [0.87, 0.47]
    ActionButton · antd: [0.87, 0.50]
    ClearButton: [0.87, 0.45]
    ConfirmCancelBtn: [0.87, 0.25]
    ConfirmOkBtn: [0.87, 0.25]
    LoadingButton: [0.87, 0.26]
    NormalCancelBtn: [0.87, 0.37]
```

The most similar is Button. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](antd-button.md) | antd | React | 84.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) | @ant-design/x | React | 64.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [NormalCancelBtn](antd-normalcancelbtn.md) | antd | React | 70.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
