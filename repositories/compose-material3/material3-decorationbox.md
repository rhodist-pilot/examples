---
name: DecorationBox
repository: compose/material3
source: commonMain/androidx/compose/material3/TextFieldDefaults.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 79.22
findings:
  - component description
  - element access
  - few inputs
  - few runtime dependencies
  - few todos
  - input naming
  - no dead code
  - simple functions
  - small files
  - style overrides
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DecorationBox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DecorationBox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DecorationBox"]{1.0000, 1.0000, 0.6000, 0.5714, 0.5477, 0.4333, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Code Quality

- **Unfinished work.** The code contains 5 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 47 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1329 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: innerTextField (slot), label (slot), placeholder (slot), leadingIcon (slot), trailingIcon (slot), prefix (slot), suffix (slot), supportingText (slot), container (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CommonDecorationBox"] --> c["DecorationBox"]
```

## Similarity

```mermaid
quadrantChart
    title DecorationBox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DecorationBox: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.22]
    AccordionContent: [0.36, 0.31]
    AccordionItem: [0.36, 0.33]
    AlertDialogContent: [0.36, 0.24]
    AlertDialogOverlay: [0.36, 0.40]
    AnchorAdapter: [0.36, 0.38]
    AnimatedNavigationItem: [0.36, 0.43]
    AnimatedNavigationItemLayout: [0.36, 0.27]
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
