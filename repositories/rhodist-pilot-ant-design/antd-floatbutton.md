---
name: FloatButton
repository: rhodist-pilot/ant-design
source: components/float-button/FloatButton.tsx
framework: React
written or installed: written
owner: none
score: 82.76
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
  - simple functions
very similar components:
  - ActionButton · @ant-design/x
  - ActionButton · antd
  - BackTop
  - Button
  - ClearButton
  - ConfirmCancelBtn
  - ConfirmOkBtn
  - LoadingButton
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FloatButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FloatButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FloatButton"]{1.0000, 1.0000, 0.6083, 0.7431, 0.6769, 0.5000, 0.9042, 1.0000, 1.0000, 0.2778, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 13 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 207272 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 30050 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 462.3 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: icon (slot), description (slot), content (slot). _Effort: large._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, classNames, styles, icon, description, content, type, shape, tooltip, href, target, badge, disabled, htmlType, aria-label. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Badge"] --> c["FloatButton"]
  p1["Button"] --> c
  p2["Tooltip"] --> c
  c --> u0["BackTop"]
  c --> u1["FloatButtonGroup"]
  c --> u2["PurePanel"]
```

**Components built on FloatButton**

- [BackTop](antd-components-float-button-backtop-backtop.md)
- [FloatButtonGroup](antd-floatbuttongroup.md)
- [PurePanel](antd-components-float-button-purepanel-purepanel.md)

## Similarity

```mermaid
quadrantChart
    title FloatButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FloatButton: [0.93, 0.50] radius: 8, color: #1a7f37
    BackTop: [0.87, 0.42]
    Button: [0.78, 0.53]
    ActionButton · ant-design/x: [0.77, 0.41]
    ActionButton · antd: [0.77, 0.44]
    ClearButton: [0.77, 0.39]
    ConfirmCancelBtn: [0.77, 0.19]
    ConfirmOkBtn: [0.77, 0.19]
    LoadingButton: [0.77, 0.20]
```

The most similar is BackTop. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BackTop](antd-components-float-button-backtop-backtop.md) | antd | React | 77.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [Button](antd-button.md) | antd | React | 84.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only Button has room for content in a button. |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ActionButton · @ant-design/x has room for content in a button. |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ActionButton · antd has room for content in a button. |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ClearButton has room for content in a button. |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ConfirmCancelBtn has room for content in a button. |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only ConfirmOkBtn has room for content in a button. |
| [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) | @ant-design/x | React | 64.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can carry a label. Only LoadingButton has room for content in a button. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
