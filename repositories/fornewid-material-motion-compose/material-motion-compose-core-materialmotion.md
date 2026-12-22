---
name: MaterialMotion
repository: fornewid/material-motion-compose
source: commonMain/soup/compose/material/motion/MaterialMotion.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 84.96
findings:
  - component description
  - element access
  - few runtime dependencies
  - style overrides
  - tree shakability
very similar components: none
component version: 2.0.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# MaterialMotion

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MaterialMotion
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["MaterialMotion"]{1.0000, 0.7500, 0.5714, 0.7619, 1.0000, 1.0000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["MaterialMotion"] --> u0["MaterialFadeThrough"]
  c --> u1["MaterialSharedAxisX"]
  c --> u2["MaterialSharedAxisY"]
  c --> u3["MaterialSharedAxisZ"]
```

**Components built on MaterialMotion**

- [MaterialFadeThrough](material-motion-compose-core-materialfadethrough.md)
- [MaterialSharedAxisX](material-motion-compose-core-materialsharedaxisx.md)
- [MaterialSharedAxisY](material-motion-compose-core-materialsharedaxisy.md)
- [MaterialSharedAxisZ](material-motion-compose-core-materialsharedaxisz.md)

## Similarity

```mermaid
quadrantChart
    title MaterialMotion
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MaterialMotion: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Semantic elements, Valid roles, Required annotations, Defined annotations, Annotation values, Exposed controls, Labels from the page, Button names, Link names, Form field names, Image names, Composed content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
