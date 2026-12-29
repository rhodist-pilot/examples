---
name: LazyLayoutPinnableItem
repository: compose/foundation
source: commonMain/androidx/compose/foundation/lazy/layout/LazyLayoutPinnableItem.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 82.83
findings:
  - element access
  - few runtime dependencies
  - import hygiene
  - input naming
  - locale aware formatting
  - style overrides
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# LazyLayoutPinnableItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LazyLayoutPinnableItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["LazyLayoutPinnableItem"]{1.0000, 0.6000, 1.0000, 0.6191, 0.8333, 1.0000, 0.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["LazyLayoutPinnableItem"]
  p1["DisposableEffect"] --> c
  c --> u0["Item · foundation"]
  c --> u1["Item · foundation"]
  c --> u2["Item · foundation"]
  c --> u3["Item · foundation"]
```

**Components built on LazyLayoutPinnableItem**

- [Item · foundation](foundation-commonmain-androidx-compose-foundation-pager-lazylayoutpager-item.md)
- [Item · foundation](foundation-compose-foundation-lazy-grid-lazygriditemprovider-f455c535-item.md)
- [Item · foundation](foundation-compose-foundation-lazy-lazylistitemprovider-550f3c12-item.md)
- [Item · foundation](foundation-lazy-staggeredgrid-lazystaggeredgriditemprovider-67552fa7-item.md)

## Similarity

```mermaid
quadrantChart
    title LazyLayoutPinnableItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LazyLayoutPinnableItem: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.18]
    A · naive-ui: [0.03, 0.33]
    A11yAccordion: [0.03, 0.11]
    A11yAlertDialog: [0.03, 0.11]
    A11yAvatar: [0.03, 0.07]
    A11yBadge: [0.03, 0.11]
    A11yBreadcrumb: [0.03, 0.11]
    A11yButton: [0.03, 0.11]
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
