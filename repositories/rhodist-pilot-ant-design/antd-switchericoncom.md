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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, treeNodeProps, switcherIcon, switcherLoadingIcon, showLine. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: switcherLoadingIcon (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 48.1 KB of code from outside its repository, most of it from @rc-component/util, @ant-design/icons, @ant-design/icons-svg. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    AvatarFallback: [0.40, 0.69]
    BitsConfigDirectionTest: [0.40, 0.67]
    CheckboxIndicator: [0.40, 0.90]
    RadioIndicator: [0.40, 0.90]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both are text. Both can appear only sometimes, and have text. | — |
| [DatePickerTitle](../compose-material3/material3-datepickertitle.md) | material3 | Jetpack Compose | 77.3 | Both are text. Both can appear only sometimes, and have text. | — |
| [DateRangePickerTitle](../compose-material3/material3-daterangepickertitle.md) | material3 | Jetpack Compose | 77.6 | Both are text. Both can appear only sometimes, and have text. | — |
| [RadioGroup.Radio](../rhodist-pilot-spark-web/spark-ui-components-radiogroup-radio.md) | @spark-ui/components | React | 83.3 | Both are text. Both can appear only sometimes, and have text. | Only RadioGroup.Radio can show content, and has room for content in text. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 71.5 | Both are text. Both can appear only sometimes, and have text. | Only AvatarFallback has text that can show content. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both are text. Both can appear only sometimes, and have text. | Only BitsConfigDirectionTest has text that can show content. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 83.8 | Both are text. Both can appear only sometimes, and have text. | Only CheckboxIndicator has text that can show content. |
| [RadioIndicator](../mui-base-ui/base-ui-react-radioindicator.md) | @base-ui/react | React | 83.8 | Both are text. Both can appear only sometimes, and have text. | Only RadioIndicator has text that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
