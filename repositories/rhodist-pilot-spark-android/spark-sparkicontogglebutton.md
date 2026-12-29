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
rhodist version: source-104857db1256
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

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **File size.** The component is 422 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
