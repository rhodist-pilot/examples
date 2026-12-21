---
name: ImageColorPicker
repository: skydoves/colorpicker-compose
source: commonMain/com/github/skydoves/colorpicker/compose/ImageColorPicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 84.99
findings:
  - component description
  - error containment
  - few runtime dependencies
  - input naming
  - loading state handling
  - no dead code
  - tree shakability
very similar components: none
component version: 1.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ImageColorPicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ImageColorPicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["ImageColorPicker"]{1.0000, 0.8333, 0.5714, 0.7619, 0.8667, 1.0000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: paletteImageBitmap (slot), wheelImageBitmap (slot), drawOnPosSelected (slot), previewImagePainter (slot). _Effort: large._

#### Code Quality

- **Dead code.** Remove the 4 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title ImageColorPicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ImageColorPicker: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Semantic elements, Valid roles, Required annotations, Defined annotations, Annotation values, Exposed controls, Labels from the page, Button names, Link names, Form field names, Image names, Composed content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
