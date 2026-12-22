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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'className', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: className. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 2.9 KB of code from outside its repository, most of it from @rc-component/util, clsx, @babel/runtime. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
