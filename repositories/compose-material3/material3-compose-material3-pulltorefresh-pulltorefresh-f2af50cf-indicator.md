---
name: Indicator
repository: compose/material3
source: commonMain/androidx/compose/material3/pulltorefresh/PullToRefresh.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 81.05
findings:
  - component description
  - composed content
  - few runtime dependencies
  - few todos
  - import hygiene
  - locale aware formatting
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Indicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Indicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Indicator"]{1.0000, 1.0000, 0.5714, 0.5477, 0.7067, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the 4 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 516 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["CircularArrowProgressIndicator"] --> c["Indicator"]
  p1["Crossfade"] --> c
  p2["IndicatorBox"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Indicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Indicator: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMountAnimationTest: [0.32, 0.35]
    AccordionMultiTest: [0.32, 0.37]
    AccordionSingleForceMountTest: [0.32, 0.35]
    AccordionSingleTest: [0.32, 0.37]
    AlertDialog: [0.32, 0.15]
    AppDevOverlayErrorBoundary: [0.32, 0.20]
    Bubble: [0.32, 0.30]
    CalendarDemo: [0.32, 0.05]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMultiTest: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionSingleForceMountTest: what it is for and what it is made of. |
| [AccordionSingleTest](../rhodist-pilot-bits-ui/tests-accordionsingletest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionSingleTest: what it is for and what it is made of. |
| [AlertDialog](../rhodist-pilot-bits-ui/docs-alertdialog.md) | docs | Svelte | 59.9 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AlertDialog: what it is for and what it is made of. |
| [AppDevOverlayErrorBoundary](../vercel-next-js/next-appdevoverlayerrorboundary.md) | next | React | 63.1 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AppDevOverlayErrorBoundary: what it is for and what it is made of. |
| [Bubble](../ant-design-x/ant-design-x-bubble.md) | @ant-design/x | React | 68.9 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in Bubble: what it is for and what it is made of. |
| [CalendarDemo](../rhodist-pilot-bits-ui/docs-calendardemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in CalendarDemo: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
