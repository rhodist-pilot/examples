---
name: ToggleItem
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 69.06
findings:
  - component description
  - controlled uncontrolled support
  - element access
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - input naming
  - loading state handling
  - simple functions
  - small files
  - style overrides
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ToggleItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToggleItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToggleItem"]{1.0000, 1.0000, 0.5833, 0.0000, 0.4286, 0.5417, 1.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: checked, shape, onClick, colors, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 2020 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ToggleItem"] --> u0["PeriodToggleImpl"]
```

**Components built on ToggleItem**

- [PeriodToggleImpl](material3-periodtoggleimpl.md)

## Similarity

```mermaid
quadrantChart
    title ToggleItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToggleItem: [0.93, 0.50] radius: 8, color: #1a7f37
    HorizontalPeriodToggle: [0.62, 0.53]
    PeriodToggleImpl: [0.62, 0.54]
    VerticalPeriodToggle: [0.62, 0.53]
    TimeInput: [0.59, 0.69]
    TimeInputImpl: [0.59, 0.47]
    BaseAction: [0.55, 0.64]
    Button · docs: [0.55, 0.51]
    Button · playground-vue: [0.55, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HorizontalPeriodToggle](material3-horizontalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both have a button that can be selected, show content and be pressed. | Only this one has room for content in a button. Only HorizontalPeriodToggle has text in a button. Not found in HorizontalPeriodToggle: what it is for. |
| [PeriodToggleImpl](material3-periodtoggleimpl.md) | material3 | Jetpack Compose | 71.4 | Both have a button that can be selected, show content and be pressed. | Only this one has room for content in a button. Only PeriodToggleImpl has text in a button. Not found in PeriodToggleImpl: what it is for. |
| [VerticalPeriodToggle](material3-verticalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both have a button that can be selected, show content and be pressed. | Only this one has room for content in a button. Only VerticalPeriodToggle has text in a button. Not found in VerticalPeriodToggle: what it is for. |
| [TimeInput](material3-timeinput.md) | material3 | Jetpack Compose | 80.2 | Both have a button that can be selected, show content and be pressed. | Only this one has room for content in a button. Only TimeInput can appear only sometimes, and has text in a button and text. Not found in TimeInput: what it is for. |
| [TimeInputImpl](material3-timeinputimpl.md) | material3 | Jetpack Compose | 67.0 | Both have a button that can be selected, show content and be pressed. | Only this one has room for content in a button. Only TimeInputImpl can appear only sometimes, and has text in a button and text. Not found in TimeInputImpl: what it is for. |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can be selected. |
| [Button · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can be selected. |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can be selected. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
