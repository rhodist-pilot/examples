---
name: WideNavigationRailLayout
repository: compose/material3
source: commonMain/androidx/compose/material3/WideNavigationRail.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 71.19
findings:
  - component description
  - error containment
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - loading state handling
  - rtl layout awareness
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WideNavigationRailLayout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WideNavigationRailLayout
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["WideNavigationRailLayout"]{1.0000, 1.0000, 0.8333, 0.0000, 0.4286, 0.6750, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, isModal, expanded, colors, shape, header, windowInsets, arrangement, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 5 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 1041 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: header (slot), content (slot). Rename them to match. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title WideNavigationRailLayout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WideNavigationRailLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.35]
    AccordionContent: [0.36, 0.44]
    AccordionItem: [0.36, 0.46]
    AlertDialogContent: [0.36, 0.37]
    AlertDialogOverlay: [0.36, 0.54]
    AnchorAdapter: [0.36, 0.52]
    AnimatedNavigationItem: [0.36, 0.57]
    AnimatedNavigationItemLayout: [0.36, 0.40]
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
