---
name: RemoveScroll
repository: theKashey/react-remove-scroll
source: dist/es2015/Combination.js
framework: React
written or installed: installed
author: thekashey@gmail.com
score: 74.49
findings:
  - component description
  - composed content
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
very similar components: none
component version: 2.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RemoveScroll

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RemoveScroll
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RemoveScroll"]{1.0000, 0.8143, 0.3956, 0.8572, 1.0000, 1.0000, 0.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className, style, classNames. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 32.0 KB of code from outside its repository, mostly from tslib, react-remove-scroll-bar, use-callback-ref. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RemoveScroll · react-remove-scroll"] --> c["RemoveScroll · react-remove-scroll"]
  c --> u0["DialogOverlay"]
  c --> u1["PopoverContent"]
  c --> u2["SelectContent"]
```

**Components built on RemoveScroll**

- [DialogOverlay](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogoverlay.md)
- [PopoverContent](../rhodist-pilot-primitives/radix-ui-react-popover-popovercontent.md)
- [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md)

## Similarity

```mermaid
quadrantChart
    title RemoveScroll
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RemoveScroll: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.30]
    AccordionContent: [0.36, 0.39]
    AccordionItem: [0.36, 0.40]
    AlertDialogContent: [0.36, 0.32]
    AlertDialogOverlay: [0.36, 0.48]
    AnchorAdapter: [0.36, 0.46]
    AnimatedNavigationItem: [0.36, 0.51]
    AnimatedNavigationItemLayout: [0.36, 0.35]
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
| [AnimatedNavigationItem](../compose-material3/material3-animatednavigationitem.md) | material3 | Jetpack Compose | 75.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItemLayout](../compose-material3/material3-animatednavigationitemlayout.md) | material3 | Jetpack Compose | 65.4 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
