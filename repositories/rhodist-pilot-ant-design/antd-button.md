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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 15 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 127949 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 454.1 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19739 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 66. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 410 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `Button.tsx:272`: React Hook useLayoutEffect has a missing dependency: 'setInnerLoading'
  - `Button.tsx:279`: React Hook useEffect contains a call to setState. Without a list of dependencies, this can lead to an infinite chain of updates.
  - `Button.tsx:296`: React Hook useEffect has a missing dependency: 'autoFocus'
  - `Button.tsx:310`: React Hook useCallback has a missing dependency: 'props'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: icon (slot). _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: href, htmlType, autoInsertSpace, type, color, variant, icon, iconPosition, iconPlacement, shape, size, disabled, loading, prefixCls, className, rootClassName, ghost, danger, block, children, classNames, styles, \_skipSemantic, style, autoFocus. _Effort: small._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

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
