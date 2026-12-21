---
name: SparkIconToggleButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButton.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 78.83
findings:
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - focus management
  - input defaults
  - keyboard operability
  - semantic elements
  - small files
  - text overflow handling
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkIconToggleButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkIconToggleButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkIconToggleButton"]{0.5294, 1.0000, 0.8958, 0.9375, 0.8923, 0.0000, 0.9661, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **File size.** The component is 422 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TooltipBox"] --> c["SparkIconToggleButton"]
  c --> u0["IconToggleButtonContrast"]
  c --> u1["IconToggleButtonFilled"]
  c --> u2["IconToggleButtonGhost"]
  c --> u3["IconToggleButtonOutlined"]
  c --> u4["IconToggleButtonTinted"]
```

**Components built on SparkIconToggleButton**

- [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md)
- [IconToggleButtonFilled](spark-icontogglebuttonfilled.md)
- [IconToggleButtonGhost](spark-icontogglebuttonghost.md)
- [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md)
- [IconToggleButtonTinted](spark-icontogglebuttontinted.md)

## Similarity

```mermaid
quadrantChart
    title SparkIconToggleButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkIconToggleButton: [0.93, 0.50] radius: 8, color: #1a7f37
    IconToggleButtonContrast: [0.42, 0.70]
    IconToggleButtonFilled: [0.42, 0.70]
    IconToggleButtonGhost: [0.42, 0.70]
    IconToggleButtonOutlined: [0.42, 0.70]
    IconToggleButtonTinted: [0.42, 0.70]
    ConfiguredIconToggleButton: [0.38, 0.29]
    SparkSwitch: [0.38, 0.56]
    Standalone: [0.38, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [IconToggleButtonFilled](spark-icontogglebuttonfilled.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [IconToggleButtonGhost](spark-icontogglebuttonghost.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [IconToggleButtonTinted](spark-icontogglebuttontinted.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [ConfiguredIconToggleButton](spark-catalog-configuredicontogglebutton.md) | spark-catalog | Jetpack Compose | 66.2 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Only ConfiguredIconToggleButton can appear only sometimes. Not found in either: what it is for. |
| [SparkSwitch](spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both can be on or off, change a value and be disabled. | Only this one has text in a tooltip, a tooltip and room for content. Not found in this one: what it is for. |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both can be on or off, change a value and be disabled. | Only this one has text in a tooltip, a tooltip and room for content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
