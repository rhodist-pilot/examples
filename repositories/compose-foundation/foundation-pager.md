---
name: Pager
repository: compose/foundation
source: commonMain/androidx/compose/foundation/pager/LazyLayoutPager.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 65.45
findings:
  - component description
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - locale aware formatting
  - no dead code
  - no debug output
  - simple functions
  - small files
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Pager

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Pager
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Pager"]{1.0000, 0.9500, 0.0000, 0.5714, 0.2208, 1.0000, 0.0000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, state, contentPadding, reverseLayout, orientation, flingBehavior, userScrollEnabled, overscrollEffect, beyondViewportPageCount, pageSpacing, pageSize, pageNestedScrollConnection, key. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unused code.** The component contains 5 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **Debug leftovers.** The component contains 6 debugging statements left over from development. Remove it. _Effort: small._
- **File size.** The component is 2715 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Pager
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Pager: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Button names, Link names, Form field names, Image names, Custom content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
