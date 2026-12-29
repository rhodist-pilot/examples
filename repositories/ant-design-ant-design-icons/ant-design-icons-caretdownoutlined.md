---
name: CaretDownOutlined
repository: ant-design/ant-design-icons
source: es/icons/CaretDownOutlined.js
framework: React
written or installed: installed
owner: none
score: 70.74
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - style overrides
very similar components:
  - AccountBookFilled
  - AccountBookOutlined
  - AccountBookTwoTone
  - AimOutlined
  - AlertFilled
  - AlertOutlined
  - AlertTwoTone
  - AlibabaOutlined
component version: 6.3.4
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CaretDownOutlined

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CaretDownOutlined
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["CaretDownOutlined"]{1.0000, 0.8000, 0.0000, 0.9286, 0.9167, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: twoToneColor, spin, rotate. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `CaretDownOutlined.js:1`: '\_extends' is a function.

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AntdIcon"] --> c["CaretDownOutlined"]
  c --> u0["ThemeEditor"]
```

**Components built on CaretDownOutlined**

- [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md)

## Similarity

```mermaid
quadrantChart
    title CaretDownOutlined
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CaretDownOutlined: [0.93, 0.50] radius: 8, color: #1a7f37
    AccountBookFilled: [0.81, 0.50]
    AccountBookOutlined: [0.81, 0.50]
    AccountBookTwoTone: [0.81, 0.50]
    AimOutlined: [0.81, 0.50]
    AlertFilled: [0.81, 0.50]
    AlertOutlined: [0.81, 0.50]
    AlertTwoTone: [0.81, 0.50]
    AlibabaOutlined: [0.81, 0.50]
```

The most similar is AccountBookFilled. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccountBookFilled](ant-design-icons-accountbookfilled.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | — |
| [AccountBookOutlined](ant-design-icons-accountbookoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | — |
| [AccountBookTwoTone](ant-design-icons-accountbooktwotone.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | — |
| [AimOutlined](ant-design-icons-aimoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | — |
| [AlertFilled](ant-design-icons-alertfilled.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | — |
| [AlertOutlined](ant-design-icons-alertoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | — |
| [AlertTwoTone](ant-design-icons-alerttwotone.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | — |
| [AlibabaOutlined](ant-design-icons-alibabaoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | — |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
