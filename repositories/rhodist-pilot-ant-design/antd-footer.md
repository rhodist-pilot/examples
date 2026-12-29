---
name: Footer
repository: rhodist-pilot/ant-design
source: components/modal/shared.tsx
framework: React
written or installed: written
owner: none
score: 73.38
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - null tolerance
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Footer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Footer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Footer"]{1.0000, 0.8000, 0.2143, 0.8769, 0.5000, 0.9167, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onOk, onCancel. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 132.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 454.1 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["DisabledContextProvider"] --> c["Footer"]
  p1["ModalContextProvider"] --> c
  p2["NormalCancelBtn"] --> c
  p3["NormalOkBtn"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Footer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Footer: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.73, 0.69]
    ActionButton · ant-design/x: [0.71, 0.56]
    ActionButton · antd: [0.71, 0.60]
    ClearButton: [0.71, 0.55]
    ConfirmCancelBtn: [0.71, 0.34]
    ConfirmOkBtn: [0.71, 0.34]
    LoadingButton: [0.71, 0.36]
    NormalCancelBtn: [0.71, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](antd-button.md) | antd | React | 84.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) | @ant-design/x | React | 64.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [NormalCancelBtn](antd-normalcancelbtn.md) | antd | React | 70.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
