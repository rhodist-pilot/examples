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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: href, type, children, disabled, ref. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: href, type, children, disabled, ref. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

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
