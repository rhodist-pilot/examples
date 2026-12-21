---
name: CenteredTrack
repository: compose/material3
source: commonMain/androidx/compose/material3/Slider.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 76.57
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input naming
  - loading state handling
  - locale aware formatting
  - no dead code
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CenteredTrack

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CenteredTrack
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CenteredTrack"]{1.0000, 1.0000, 0.8333, 0.5714, 0.4286, 0.4500, 1.0000, 0.0000, 0.7500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 65. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 2361 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 4 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: drawStopIndicator (slot), drawTick (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["TrackImpl"] --> c["CenteredTrack"]
```

## Similarity

```mermaid
quadrantChart
    title CenteredTrack
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CenteredTrack: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.28]
    A · naive-ui: [0.03, 0.43]
    A11yAccordion: [0.03, 0.22]
    A11yAlertDialog: [0.03, 0.22]
    A11yAvatar: [0.03, 0.17]
    A11yBadge: [0.03, 0.22]
    A11yBreadcrumb: [0.03, 0.22]
    A11yButton: [0.03, 0.22]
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
