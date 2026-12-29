---
name: IconWrapper
repository: rhodist-pilot/ant-design
source: components/button/IconWrapper.tsx
framework: React
written or installed: written
owner: none
score: 78.78
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# IconWrapper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconWrapper
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["IconWrapper"]{1.0000, 0.8333, 0.2143, 0.8800, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, style, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["IconWrapper"] --> u0["Button"]
  c --> u1["DefaultLoadingIcon"]
```

**Components built on IconWrapper**

- [Button](antd-button.md)
- [DefaultLoadingIcon](antd-defaultloadingicon.md)

## Similarity

```mermaid
quadrantChart
    title IconWrapper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge · acme/react: [0.68, 0.05]
    Badge · fixture/feature-react-wrapper: [0.68, 0.62]
    Chip.Content: [0.68, 0.48]
    Chip.LeadingIcon: [0.68, 0.44]
    Chip.TrailingIcon: [0.68, 0.44]
    ChipIcon: [0.68, 0.48]
    Combobox.ItemText: [0.68, 0.49]
    Dropdown.ItemText: [0.68, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge · @acme/react](../rhodist-pilot-acme-design-system/acme-react-badge.md) | @acme/react | React | 51.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Badge · @fixture/feature-react-wrapper](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badge.md) | @fixture/feature-react-wrapper | React | 85.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.Content](../rhodist-pilot-spark-web/spark-ui-components-chip-content.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-leadingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.TrailingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-trailingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [ChipIcon](../rhodist-pilot-spark-web/spark-ui-components-chipicon.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Combobox.ItemText](../rhodist-pilot-spark-web/spark-ui-components-combobox-itemtext.md) | @spark-ui/components | React | 78.0 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Dropdown.ItemText](../rhodist-pilot-spark-web/spark-ui-components-dropdown-itemtext.md) | @spark-ui/components | React | 76.1 | Both are text. Both have text that can show content, and have room for content in text. | — |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
