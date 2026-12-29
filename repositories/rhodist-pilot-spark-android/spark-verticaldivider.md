---
name: VerticalDivider
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 74.33
findings:
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input naming
  - rtl layout awareness
  - simple functions
  - spacing tokens
  - theme compatibility
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# VerticalDivider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VerticalDivider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["VerticalDivider"]{0.5309, 0.8333, 0.6250, 0.8600, 0.3334, 0.9500, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Right-to-left layout.** The layout has 2 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: label (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["LabelledDivider"] --> c["VerticalDivider"]
```

## Similarity

```mermaid
quadrantChart
    title VerticalDivider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VerticalDivider: [0.93, 0.50] radius: 8, color: #1a7f37
    HorizontalDivider: [0.56, 0.58]
    Divider · naive-ui: [0.50, 0.45]
    DateEntryContainer: [0.41, 0.55]
    DatePicker: [0.41, 0.54]
    DateRangePicker: [0.41, 0.56]
    Divider · antd: [0.36, 0.61]
    MenuSeparator: [0.34, 0.28]
    AccordionMountAnimationTest: [0.32, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HorizontalDivider](spark-horizontaldivider.md) | spark | Jetpack Compose | 78.9 | Both are separators. Both can appear only sometimes and show content, and have a separator and room for content. | — |
| [Divider · naive-ui](../rhodist-pilot-naive-ui/naive-ui-divider.md) | naive-ui | Vue | 71.2 | Both are separators. Both can appear only sometimes and show content, and have a separator. | Only this one has room for content. Only Divider · naive-ui has room for content in a separator. |
| [DateEntryContainer](../compose-material3/material3-dateentrycontainer.md) | material3 | Jetpack Compose | 77.4 | Both can appear only sometimes and show content, and have a separator and room for content. | Not found in DateEntryContainer: what it is for. |
| [DatePicker](../compose-material3/material3-datepicker.md) | material3 | Jetpack Compose | 76.9 | Both can appear only sometimes and show content, and have a separator and room for content. | Not found in DatePicker: what it is for. |
| [DateRangePicker](../compose-material3/material3-daterangepicker.md) | material3 | Jetpack Compose | 78.2 | Both can appear only sometimes and show content, and have a separator and room for content. | Not found in DateRangePicker: what it is for. |
| [Divider · antd](../rhodist-pilot-ant-design/antd-divider.md) | antd | React | 81.0 | Both are separators. Both can appear only sometimes and show content, and have a separator. | Only this one has room for content. Only Divider · antd has text that can show content, and has text in a separator and room for content in text. |
| [MenuSeparator](../rhodist-pilot-bits-ui/bits-ui-menuseparator.md) | bits-ui | Svelte | 60.9 | Both are separators. Both can appear only sometimes and show content, and have a separator and room for content. | Only MenuSeparator has a separator that can show content, and has room for content in a separator. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in AccordionMountAnimationTest: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
