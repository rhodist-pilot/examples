---
name: ActionButton
repository: rhodist-pilot/ant-design
source: components/_util/ActionButton.tsx
framework: React
written or installed: written
owner: none
score: 79.19
findings:
  - component description
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - null tolerance
  - simple functions
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ActionButton · @ant-design/x
  - Button
  - ClearButton
  - ConfirmCancelBtn
  - ConfirmOkBtn
  - LoadingButton
  - NormalCancelBtn
  - NormalOkBtn
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ActionButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ActionButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ActionButton"]{1.0000, 1.0000, 0.6429, 0.2429, 0.8615, 0.5000, 0.9625, 1.0000, 1.0000, 0.3334, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: type, actionFn, close, autoFocus, prefixCls, buttonProps, emitEvent, quitOnNullishReturnValue, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 130.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 454.1 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: close (event). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["ActionButton"]
  c --> u0["ConfirmCancelBtn"]
  c --> u1["ConfirmOkBtn"]
  c --> u2["Overlay"]
```

**Components built on ActionButton**

- [ConfirmCancelBtn](antd-confirmcancelbtn.md)
- [ConfirmOkBtn](antd-confirmokbtn.md)
- [Overlay](antd-components-popconfirm-purepanel-overlay.md)

## Similarity

```mermaid
quadrantChart
    title ActionButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ActionButton · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.88, 0.59]
    ActionButton · ant-design/x: [0.87, 0.46]
    ClearButton: [0.87, 0.45]
    ConfirmCancelBtn: [0.87, 0.25]
    ConfirmOkBtn: [0.87, 0.25]
    LoadingButton: [0.87, 0.26]
    NormalCancelBtn: [0.87, 0.36]
    NormalOkBtn: [0.87, 0.35]
```

The most similar is Button. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](antd-button.md) | antd | React | 84.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) | @ant-design/x | React | 64.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [NormalCancelBtn](antd-normalcancelbtn.md) | antd | React | 70.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [NormalOkBtn](antd-normalokbtn.md) | antd | React | 70.3 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
