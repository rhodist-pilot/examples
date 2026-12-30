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
rhodist version: source-253f0ffe9790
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 23 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: classNames, styles, backTop, prefixCls, className, rootClassName, style, icon, description, content, type, shape, tooltip, href, badge, disabled, htmlType, aria-label, trigger, open, onOpenChange, closeIcon, placement, target. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 242.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 34.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 467.4 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot), description (slot), content (slot), closeIcon (slot). Rename them to match. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
    FloatButtonGroup: [0.68, 0.63]
    BackTop: [0.67, 0.66]
    FloatButton: [0.67, 0.74]
    Button: [0.59, 0.77]
    Input.Search: [0.59, 0.63]
    ConfirmContent: [0.59, 0.56]
    Overlay: [0.58, 0.67]
    PurePanel · antd: [0.58, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FloatButtonGroup](antd-floatbuttongroup.md) | antd | React | 76.0 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [BackTop](antd-components-float-button-backtop-backtop.md) | antd | React | 77.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover. Not found in this one: what it is for. |
| [FloatButton](antd-floatbutton.md) | antd | React | 82.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover. Not found in this one: what it is for. |
| [Button](antd-button.md) | antd | React | 84.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in this one: what it is for. |
| [Input.Search](antd-input-search.md) | antd | React | 76.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in either: what it is for. |
| [ConfirmContent](antd-confirmcontent.md) | antd | React | 72.2 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in either: what it is for. |
| [Overlay](antd-components-popconfirm-purepanel-overlay.md) | antd | React | 78.5 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in either: what it is for. |
| [PurePanel · antd](antd-components-tour-purepanel-purepanel.md) | antd | React | 74.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Only PurePanel · antd has a button that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
