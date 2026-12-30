---
name: LazyGrid
repository: compose/foundation
source: commonMain/androidx/compose/foundation/lazy/grid/LazyGrid.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 70.97
findings:
  - component description
  - composed content
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - input naming
  - loading state handling
  - no dead code
  - simple functions
  - small files
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# LazyGrid

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LazyGrid
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["LazyGrid"]{1.0000, 1.0000, 0.8286, 0.0000, 0.5714, 0.3083, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, state, slots, contentPadding, reverseLayout, isVertical, flingBehavior, userScrollEnabled, overscrollEffect, verticalArrangement, horizontalArrangement, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Import structure.** The code has 13 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unused code.** The component contains 5 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **File size.** The component is 3148 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["LazyLayout"] --> c["LazyGrid"]
  c --> u0["LazyHorizontalGrid"]
  c --> u1["LazyVerticalGrid"]
```

**Components built on LazyGrid**

- [LazyHorizontalGrid](foundation-lazyhorizontalgrid.md)
- [LazyVerticalGrid](foundation-lazyverticalgrid.md)

## Similarity

```mermaid
quadrantChart
    title LazyGrid
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LazyGrid: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.38]
    A · naive-ui: [0.03, 0.52]
    A11yAccordion: [0.03, 0.31]
    A11yAlertDialog: [0.03, 0.31]
    A11yAvatar: [0.03, 0.26]
    A11yBadge: [0.03, 0.31]
    A11yBreadcrumb: [0.03, 0.31]
    A11yButton: [0.03, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A · docs](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | — | Only A · docs has a link that can open somewhere else, show content and go somewhere. Not found in this one: what it is for and what it is made of. |
| [A · naive-ui](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | — | Only A · naive-ui can show content. Not found in this one: what it is for and what it is made of. Not found in A · naive-ui: what it is for. |
| [A11yAccordion](../rhodist-pilot-spark-web/spark-a11yaccordion.md) | spark | React | 59.7 | — | Only A11yAccordion has a region that can carry a label, and has a button that can control another part and open and close. Not found in this one: what it is for and what it is made of. |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | — | Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a region that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yAvatar](../rhodist-pilot-spark-web/spark-a11yavatar.md) | spark | React | 56.8 | — | Only A11yAvatar has a status that can carry a label and show content, and has an image that can be hidden. Not found in this one: what it is for and what it is made of. |
| [A11yBadge](../rhodist-pilot-spark-web/spark-a11ybadge.md) | spark | React | 59.7 | — | Only A11yBadge has a status that can carry a label and show content, and has a button that can announce changes. Not found in this one: what it is for and what it is made of. |
| [A11yBreadcrumb](../rhodist-pilot-spark-web/spark-a11ybreadcrumb.md) | spark | React | 59.7 | — | Only A11yBreadcrumb has a link that can mark the current item, has a navigation that can carry a label, and has a list that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yButton](../rhodist-pilot-spark-web/spark-a11ybutton.md) | spark | React | 59.7 | — | Only A11yButton has a button that can announce changes, show that it is busy and be disabled. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
