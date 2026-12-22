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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, isModal, expanded, colors, shape, header, windowInsets, arrangement, content. _Effort: small._

#### Internationalization

- **Right-to-left layout.** Replace the physical directional property with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 5 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 1041 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: header (slot), content (slot). _Effort: large._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
