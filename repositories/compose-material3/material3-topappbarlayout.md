---
name: TopAppBarLayout
repository: compose/material3
source: commonMain/androidx/compose/material3/AppBar.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 79.59
findings:
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - loading state handling
  - locale aware formatting
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TopAppBarLayout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TopAppBarLayout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TopAppBarLayout"]{1.0000, 0.6400, 0.9365, 0.4286, 0.5625, 1.0000, 0.6000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 9 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 2465 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 25 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot), subtitle (slot), navigationIcon (slot), actions (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Documentation

- **Input documentation.** Undocumented inputs: subtitle, subtitleTextStyle. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["TopAppBarLayout"]
  p1["ProvideContentColorTextStyle"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TopAppBarLayout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TopAppBarLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.21]
    AccordionContent: [0.36, 0.30]
    AccordionItem: [0.36, 0.32]
    AlertDialogContent: [0.36, 0.23]
    AlertDialogOverlay: [0.36, 0.40]
    AnchorAdapter: [0.36, 0.38]
    AnimatedNavigationItem: [0.36, 0.43]
    AnimatedNavigationItemLayout: [0.36, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogContent](../rhodist-pilot-bits-ui/bits-ui-alertdialogcontent.md) | bits-ui | Svelte | 63.6 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogOverlay](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnchorAdapter](../rhodist-pilot-naive-ui/naive-ui-anchoradapter.md) | naive-ui | Vue | 72.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItem](material3-animatednavigationitem.md) | material3 | Jetpack Compose | 75.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItemLayout](material3-animatednavigationitemlayout.md) | material3 | Jetpack Compose | 65.4 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
