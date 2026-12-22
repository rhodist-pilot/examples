---
name: LazyLayout
repository: compose/foundation
source: commonMain/androidx/compose/foundation/lazy/layout/LazyLayout.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 84.23
findings:
  - composed content
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - no dead code
  - no debug output
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# LazyLayout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LazyLayout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["LazyLayout"]{1.0000, 0.9000, 1.0000, 0.6191, 0.1167, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Code Quality

- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Debug leftovers.** Remove the 2 debug artifacts. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 44. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 2829 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 3 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["LazyLayout"] --> u0["LazyGrid"]
  c --> u1["LazyList"]
  c --> u2["LazyStaggeredGrid"]
```

**Components built on LazyLayout**

- [LazyGrid](foundation-lazygrid.md)
- [LazyList](foundation-lazylist.md)
- [LazyStaggeredGrid](foundation-lazystaggeredgrid.md)

## Similarity

```mermaid
quadrantChart
    title LazyLayout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LazyLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.16]
    A · naive-ui: [0.03, 0.30]
    A11yAccordion: [0.03, 0.09]
    A11yAlertDialog: [0.03, 0.09]
    A11yAvatar: [0.03, 0.04]
    A11yBadge: [0.03, 0.09]
    A11yBreadcrumb: [0.03, 0.09]
    A11yButton: [0.03, 0.09]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
