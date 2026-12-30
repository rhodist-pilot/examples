---
name: Separator
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/separator/components/separator.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 65.52
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Separator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Separator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Separator"]{0.5000, 1.0000, 0.7500, 0.1667, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, ref, child, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from svelte-toolbelt, inline-style-parser, style-to-object. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Separator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Separator: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsList: [0.32, 0.48]
    Divider: [0.28, 0.81]
    A11yDivider: [0.26, 0.32]
    Affix: [0.22, 0.73]
    Anchor: [0.22, 0.64]
    CalendarHeading: [0.22, 0.54]
    CommandGroup: [0.22, 0.59]
    CommandSeparator: [0.22, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsList](bits-ui-tabslist.md) | bits-ui | Svelte | 64.5 | Both can run in a set direction, appear only sometimes and show content, and have room for content. | Only this one can be hidden. Not found in this one: what it is for. |
| [Divider](../rhodist-pilot-spark-web/spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both can run in a set direction and show content, and have room for content. | Only this one can be hidden and appear only sometimes. Not found in this one: what it is for. |
| [A11yDivider](../rhodist-pilot-spark-web/spark-a11ydivider.md) | spark | React | 54.6 | Both can run in a set direction, appear only sometimes and show content. | Only this one can be hidden, and has room for content. Only A11yDivider has a separator in a region and text in a region. Not found in this one: what it is for. |
| [Affix](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one can run in a set direction. Not found in either: what it is for. |
| [Anchor](../rhodist-pilot-ant-design/antd-anchor.md) | antd | React | 74.2 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one can run in a set direction. Not found in either: what it is for. |
| [CalendarHeading](bits-ui-calendarheading.md) | bits-ui | Svelte | 68.1 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one can run in a set direction. Not found in either: what it is for. |
| [CommandGroup](bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one can run in a set direction. Not found in either: what it is for. |
| [CommandSeparator](bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one can run in a set direction. Not found in either: what it is for. |
