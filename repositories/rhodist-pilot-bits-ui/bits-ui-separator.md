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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, child, children. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.7 KB of code from outside its repository, most of it from svelte-toolbelt, inline-style-parser, style-to-object. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    Anchor: [0.22, 0.62]
    CalendarHeading: [0.22, 0.50]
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
| [Anchor](../rhodist-pilot-ant-design/antd-anchor.md) | antd | React | 73.0 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one can run in a set direction. Not found in either: what it is for. |
| [CalendarHeading](bits-ui-calendarheading.md) | bits-ui | Svelte | 65.3 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one can run in a set direction. Not found in either: what it is for. |
| [CommandGroup](bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one can run in a set direction. Not found in either: what it is for. |
| [CommandSeparator](bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one can run in a set direction. Not found in either: what it is for. |
