---
name: HsvColorPicker
repository: skydoves/colorpicker-compose
source: commonMain/com/github/skydoves/colorpicker/compose/HsvColorPicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 89.49
findings:
  - component description
  - few runtime dependencies
  - input naming
  - tree shakability
very similar components: none
component version: 1.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# HsvColorPicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title HsvColorPicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["HsvColorPicker"]{1.0000, 0.8333, 0.5714, 0.7619, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: wheelImageBitmap (slot), drawOnPosSelected (slot). Rename them to match. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title HsvColorPicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    HsvColorPicker: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Button names, Link names, Form field names, Image names, Custom content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
