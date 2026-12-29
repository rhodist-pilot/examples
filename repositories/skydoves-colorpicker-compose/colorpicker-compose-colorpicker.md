---
name: ColorPicker
repository: skydoves/colorpicker-compose
source: commonMain/com/github/skydoves/colorpicker/compose/ColorPicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 94.12
findings:
  - few runtime dependencies
  - input naming
  - no dead code
  - small files
very similar components: none
component version: 1.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ColorPicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ColorPicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["ColorPicker"]{1.0000, 0.8333, 1.0000, 0.8571, 0.7975, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Code Quality

- **Unused code.** The component contains 5 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **File size.** The component is 429 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: wheelImageBitmap (slot), drawOnPosSelected (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title ColorPicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ColorPicker: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Button names, Link names, Form field names, Image names, Custom content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
