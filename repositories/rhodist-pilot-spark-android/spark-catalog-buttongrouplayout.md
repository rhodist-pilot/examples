---
name: ButtonGroupLayout
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ButtonGroup.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 54.29
findings:
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - input naming
  - rtl layout awareness
  - spacing tokens
  - state coverage
  - test existence
  - text overflow handling
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ButtonGroupLayout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonGroupLayout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ButtonGroupLayout"]{0.6291, 0.8333, 0.0714, 0.0000, 0.0000, 1.0000, 1.0000, 0.4444, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, modifier, content. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Right-to-left layout.** Replace the physical directional property with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  c["ButtonGroupLayout"] --> u0["ButtonGroup"]
```

**Components built on ButtonGroupLayout**

- [ButtonGroup](spark-catalog-buttongroup.md)

## Similarity

```mermaid
quadrantChart
    title ButtonGroupLayout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonGroupLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleIcon: [0.52, 0.87]
    Badge.Ribbon: [0.52, 0.84]
    ButtonGroup: [0.52, 0.62]
    Field: [0.52, 0.80]
    NzRibbon: [0.52, 0.85]
    StatusButtonGroup: [0.52, 0.61]
    SupportingText: [0.52, 0.65]
    AlertDialog.Description: [0.48, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleIcon](../rhodist-pilot-primitives/radix-ui-react-accessible-icon-accessibleicon.md) | @radix-ui/react-accessible-icon | React | 76.7 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Badge.Ribbon](../rhodist-pilot-ant-design/antd-badge-ribbon.md) | antd | React | 74.5 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [ButtonGroup](spark-catalog-buttongroup.md) | spark-catalog | Jetpack Compose | 61.3 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Field](../rhodist-pilot-known-components/fixture-feature-react-composition-field.md) | @fixture/feature-react-composition | React | 72.0 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [NzRibbon](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzribbon.md) | ng-zorro-antd | Angular | 75.6 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [StatusButtonGroup](spark-catalog-statusbuttongroup.md) | spark-catalog | Jetpack Compose | 60.9 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [SupportingText](spark-supportingtext.md) | spark | Jetpack Compose | 63.1 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Only this one has room for content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
