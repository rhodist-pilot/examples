---
name: Button
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/button/components/button.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 68.53
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Button"]{1.0000, 1.0000, 0.5667, 0.0714, 0.0000, 0.7857, 1.0000, 1.0000, 0.4000, 1.0000, 1.0000, 0.8696}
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
- **Input documentation.** Undocumented inputs: href, type, children, disabled, ref. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: href, type, children, disabled, ref. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button: [0.93, 0.50] radius: 8, color: #1a7f37
    NzButton: [0.62, 0.67]
    CalendarDay: [0.59, 0.39]
    CalendarNextButton: [0.59, 0.47]
    CalendarPrevButton: [0.59, 0.47]
    DialogClose: [0.57, 0.47]
    ToolbarButton: [0.57, 0.55]
    ChipDashed: [0.56, 0.85]
    FilledIconButton: [0.56, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has a button that can go somewhere. Only NzButton can appear only sometimes, and has text in a button. |
| [CalendarDay](bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has a button that can go somewhere. Only CalendarDay can appear only sometimes, has a button that can carry a label, and has room for content. |
| [CalendarNextButton](bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has a button that can go somewhere. Only CalendarNextButton can appear only sometimes, has a button that can carry a label, and has room for content. |
| [CalendarPrevButton](bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has a button that can go somewhere. Only CalendarPrevButton can appear only sometimes, has a button that can carry a label, and has room for content. |
| [DialogClose](bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has a button that can go somewhere. Only DialogClose can appear only sometimes, has a button that can respond to keys, and has room for content. |
| [ToolbarButton](bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has a button that can go somewhere. Only ToolbarButton can appear only sometimes, has a button that can respond to keys, and has room for content. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only this one has a button that can go somewhere and take focus. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only this one has a button that can go somewhere and take focus. |
