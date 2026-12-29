---
name: SwitcherIconCom
repository: rhodist-pilot/ant-design
source: components/tree/utils/iconUtil.tsx
framework: React
written or installed: written
owner: none
score: 60.02
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SwitcherIconCom

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitcherIconCom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SwitcherIconCom"]{1.0000, 0.5000, 0.2143, 0.0000, 0.5000, 0.8292, 1.0000, 0.3333, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, treeNodeProps, switcherIcon, switcherLoadingIcon, showLine. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: switcherLoadingIcon (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 48.1 KB of code from outside its repository, mostly from @rc-component/util, @ant-design/icons, @ant-design/icons-svg. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 17 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CaretDownFilled"] --> c["SwitcherIconCom"]
  p1["FileOutlined"] --> c
  p2["LoadingOutlined"] --> c
  p3["MinusSquareOutlined"] --> c
  p4["PlusSquareOutlined"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SwitcherIconCom
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitcherIconCom: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeView: [0.52, 0.92]
    DatePickerTitle: [0.52, 0.79]
    DateRangePickerTitle: [0.52, 0.79]
    RadioGroup.Radio: [0.47, 0.89]
    AvatarFallback: [0.40, 0.71]
    BitsConfigDirectionTest: [0.40, 0.67]
    CheckboxIndicator: [0.40, 0.92]
    RadioIndicator: [0.40, 0.92]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both are text. Both can appear only sometimes, and have text. | — |
| [DatePickerTitle](../compose-material3/material3-datepickertitle.md) | material3 | Jetpack Compose | 77.3 | Both are text. Both can appear only sometimes, and have text. | — |
| [DateRangePickerTitle](../compose-material3/material3-daterangepickertitle.md) | material3 | Jetpack Compose | 77.6 | Both are text. Both can appear only sometimes, and have text. | — |
| [RadioGroup.Radio](../rhodist-pilot-spark-web/spark-ui-components-radiogroup-radio.md) | @spark-ui/components | React | 83.3 | Both are text. Both can appear only sometimes, and have text. | Only RadioGroup.Radio can show content, and has room for content in text. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both are text. Both can appear only sometimes, and have text. | Only AvatarFallback has text that can show content. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both are text. Both can appear only sometimes, and have text. | Only BitsConfigDirectionTest has text that can show content. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 84.9 | Both are text. Both can appear only sometimes, and have text. | Only CheckboxIndicator has text that can show content. |
| [RadioIndicator](../mui-base-ui/base-ui-react-radioindicator.md) | @base-ui/react | React | 84.9 | Both are text. Both can appear only sometimes, and have text. | Only RadioIndicator has text that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
