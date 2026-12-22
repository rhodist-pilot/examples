---
name: PurePanel
repository: rhodist-pilot/ant-design
source: components/float-button/PurePanel.tsx
framework: React
written or installed: written
owner: none
score: 68.38
findings:
  - accessibility tests
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PurePanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PurePanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["PurePanel"]{1.0000, 0.6042, 0.2257, 0.6769, 0.5000, 1.0000, 1.0000, 0.0000, 0.0400, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 23 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles, backTop, prefixCls, className, rootClassName, style, icon, description, content, type, shape, tooltip, href, badge, disabled, htmlType, aria-label, trigger, open, onOpenChange, closeIcon, placement, target. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 242480 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 34636 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 467.4 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: icon (slot), description (slot), content (slot), closeIcon (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BackTop"] --> c["PurePanel"]
  p1["FloatButton"] --> c
  p2["FloatButtonGroup"] --> c
  p3["PureFloatButton"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PurePanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PurePanel · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatButtonGroup: [0.68, 0.58]
    BackTop: [0.67, 0.66]
    FloatButton: [0.67, 0.74]
    Button: [0.59, 0.77]
    Input.Search: [0.59, 0.63]
    ConfirmContent: [0.59, 0.54]
    Overlay: [0.58, 0.64]
    PurePanel · antd: [0.58, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FloatButtonGroup](antd-floatbuttongroup.md) | antd | React | 73.0 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [BackTop](antd-components-float-button-backtop-backtop.md) | antd | React | 77.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover. Not found in this one: what it is for. |
| [FloatButton](antd-floatbutton.md) | antd | React | 82.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover. Not found in this one: what it is for. |
| [Button](antd-button.md) | antd | React | 84.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in this one: what it is for. |
| [Input.Search](antd-input-search.md) | antd | React | 76.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in either: what it is for. |
| [ConfirmContent](antd-confirmcontent.md) | antd | React | 71.0 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in either: what it is for. |
| [Overlay](antd-components-popconfirm-purepanel-overlay.md) | antd | React | 76.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in either: what it is for. |
| [PurePanel · antd](antd-components-tour-purepanel-purepanel.md) | antd | React | 74.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Only PurePanel · antd has a button that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
