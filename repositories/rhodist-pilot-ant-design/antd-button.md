---
name: Button
repository: rhodist-pilot/ant-design
source: components/button/Button.tsx
framework: React
written or installed: written
owner: none
score: 84.76
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - small files
  - validated urls
very similar components:
  - ActionButton · @ant-design/x
  - ActionButton · antd
  - ClearButton
  - ConfirmCancelBtn
  - ConfirmOkBtn
  - LoadingButton
  - NormalCancelBtn
  - NormalOkBtn
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Button"]{1.0000, 1.0000, 0.6977, 0.7425, 0.9077, 0.5000, 0.6861, 1.0000, 1.0000, 0.4000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 15 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 127.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 454.1 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 66 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 410 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 4 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Button.tsx:272`: React Hook useLayoutEffect has a missing dependency: 'setInnerLoading'
  - `Button.tsx:279`: React Hook useEffect contains a call to setState. Without a list of dependencies, this can lead to an infinite chain of updates.
  - `Button.tsx:296`: React Hook useEffect has a missing dependency: 'autoFocus'
  - `Button.tsx:310`: React Hook useCallback has a missing dependency: 'props'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot). Rename them to match. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, rootClassName, children, \_skipSemantic, style, autoFocus. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Compact"] --> c["Button"]
  p1["DefaultLoadingIcon"] --> c
  p2["IconWrapper"] --> c
  p3["Wave"] --> c
  c --> u0["ActionButton · @ant-design/x"]
  c --> u1["ActionButton · antd"]
  c --> u2["FloatButton"]
  c --> u3["Input.Search"]
  c --> u4["NormalCancelBtn"]
  c --> u5["NormalOkBtn"]
  c --> u6["Overlay"]
  c --> u7["PickerButton"]
  c --> u8["SenderSwitch"]
  c --> u9["ThemeEditor"]
  c --> u10["2 more"]
```

**Components built on Button**

- [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md)
- [ActionButton · antd](antd-actionbutton.md)
- [FloatButton](antd-floatbutton.md)
- [Input.Search](antd-input-search.md)
- [NormalCancelBtn](antd-normalcancelbtn.md)
- [NormalOkBtn](antd-normalokbtn.md)
- [Overlay](antd-components-popconfirm-purepanel-overlay.md)
- [PickerButton](antd-pickerbutton.md)
- [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md)
- [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md)

<details>
<summary>2 more</summary>

- [TourPanel](antd-tourpanel.md)
- [Transfer.Operation](antd-transfer-operation.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button: [0.93, 0.50] radius: 8, color: #1a7f37
    ActionButton · ant-design/x: [0.88, 0.37]
    ActionButton · antd: [0.88, 0.41]
    ClearButton: [0.88, 0.36]
    ConfirmCancelBtn: [0.88, 0.15]
    ConfirmOkBtn: [0.88, 0.15]
    LoadingButton: [0.88, 0.17]
    NormalCancelBtn: [0.88, 0.27]
    NormalOkBtn: [0.88, 0.26]
```

The most similar is ActionButton · @ant-design/x. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) | @ant-design/x | React | 64.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [NormalCancelBtn](antd-normalcancelbtn.md) | antd | React | 70.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [NormalOkBtn](antd-normalokbtn.md) | antd | React | 70.3 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
