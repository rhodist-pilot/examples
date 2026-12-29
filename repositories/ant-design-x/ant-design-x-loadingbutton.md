---
name: LoadingButton
repository: ant-design/x
source: es/sender/components/LoadingButton/index.js
framework: React
written or installed: installed
owner: none
score: 64.83
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - typed inputs
very similar components:
  - ActionButton · @ant-design/x
  - ActionButton · antd
  - Button
  - ClearButton
  - ConfirmCancelBtn
  - ConfirmOkBtn
  - NormalCancelBtn
  - NormalOkBtn
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# LoadingButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LoadingButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["LoadingButton"]{1.0000, 0.5000, 0.0000, 0.5000, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: className. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: className. Add a type to each one. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 2.9 KB of code from outside its repository, mostly from @rc-component/util, clsx, @babel/runtime. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ActionButton"] --> c["LoadingButton"]
  c --> u0["Sender"]
```

**Components built on LoadingButton**

- [Sender](ant-design-x-sender.md)

## Similarity

```mermaid
quadrantChart
    title LoadingButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LoadingButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.88, 0.83]
    ActionButton · ant-design/x: [0.87, 0.70]
    ActionButton · antd: [0.87, 0.74]
    ClearButton: [0.87, 0.69]
    ConfirmCancelBtn: [0.87, 0.49]
    ConfirmOkBtn: [0.87, 0.49]
    NormalCancelBtn: [0.87, 0.60]
    NormalOkBtn: [0.87, 0.59]
```

The most similar is Button. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](../rhodist-pilot-ant-design/antd-button.md) | antd | React | 84.8 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ActionButton · @ant-design/x](ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ActionButton · antd](../rhodist-pilot-ant-design/antd-actionbutton.md) | antd | React | 79.2 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ClearButton](ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ConfirmCancelBtn](../rhodist-pilot-ant-design/antd-confirmcancelbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [ConfirmOkBtn](../rhodist-pilot-ant-design/antd-confirmokbtn.md) | antd | React | 63.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [NormalCancelBtn](../rhodist-pilot-ant-design/antd-normalcancelbtn.md) | antd | React | 70.9 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |
| [NormalOkBtn](../rhodist-pilot-ant-design/antd-normalokbtn.md) | antd | React | 70.3 | Both are buttons. Both have a link that can take focus, be disabled, be pressed and show content. | — |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
