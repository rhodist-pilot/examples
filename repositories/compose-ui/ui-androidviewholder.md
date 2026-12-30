---
name: AndroidViewHolder
repository: compose/ui
source: androidMain/androidx/compose/ui/viewinterop/AndroidViewHolder.android.kt
framework: Android Views
written or installed: installed
owner: none
score: 73.48
findings:
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - no dead code
  - small files
  - typed inputs
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# AndroidViewHolder

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AndroidViewHolder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["AndroidViewHolder"]{1.0000, 0.5500, 0.7143, 0.0000, 0.6692, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: update (event), reset (event), release (event). Rename them to match. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: modifier, density, lifecycleOwner, savedStateRegistryOwner, isValidOwnerScope, layoutNode. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 591 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Documentation

- **Input documentation.** Undocumented inputs: reset, release, onModifierChanged, onDensityChanged, onRequestDisallowInterceptTouchEvent, isValidOwnerScope. Say what each one controls, which values it accepts and its default. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title AndroidViewHolder
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AndroidViewHolder: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Keyboard use, Keyboard focus, Button names, Link names, Form field names, Image names.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
