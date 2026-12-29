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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: visibilityHeight, onClick, target, prefixCls, children, className, rootClassName, style, duration, showProgress, classNames, styles, icon, description, content, type, shape, tooltip, href, badge, disabled, htmlType, aria-label. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 15 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 215.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 31.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 464.4 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot), description (slot), content (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
