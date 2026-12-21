---
name: BackTop
repository: rhodist-pilot/ant-design
source: components/float-button/BackTop.tsx
framework: React
written or installed: written
owner: none
score: 77.77
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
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
  - FloatButton
  - LoadingButton
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# BackTop

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BackTop
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BackTop"]{1.0000, 1.0000, 0.6825, 0.2143, 0.6769, 0.5000, 0.9167, 1.0000, 0.3478, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: visibilityHeight, onClick, target, prefixCls, children, className, rootClassName, style, duration, showProgress, classNames, styles, icon, description, content, type, shape, tooltip, href, badge, disabled, htmlType, aria-label. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 15 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 215534 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 31373 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 464.4 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: icon (slot), description (slot), content (slot). _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["BackTop"]
  p1["FloatButton"] --> c
  c --> u0["PurePanel"]
```

**Components built on BackTop**

- [PurePanel](antd-components-float-button-purepanel-purepanel.md)

## Similarity

```mermaid
quadrantChart
    title BackTop
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BackTop: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatButton: [0.87, 0.58]
    Button: [0.78, 0.62]
    ActionButton · ant-design/x: [0.77, 0.49]
    ActionButton · antd: [0.77, 0.52]
    ClearButton: [0.77, 0.47]
    ConfirmCancelBtn: [0.77, 0.27]
    ConfirmOkBtn: [0.77, 0.27]
    LoadingButton: [0.77, 0.28]
```

The most similar is FloatButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FloatButton](antd-floatbutton.md) | antd | React | 82.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [Button](antd-button.md) | antd | React | 84.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only Button has room for content in a button. |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ActionButton · @ant-design/x has room for content in a button. |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ActionButton · antd has room for content in a button. |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ClearButton has room for content in a button. |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ConfirmCancelBtn has room for content in a button. |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ConfirmOkBtn has room for content in a button. |
| [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) | @ant-design/x | React | 64.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only LoadingButton has room for content in a button. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
