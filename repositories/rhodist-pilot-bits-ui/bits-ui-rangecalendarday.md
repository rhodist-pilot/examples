---
name: RangeCalendarDay
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/range-calendar/components/range-calendar-day.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 62.22
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - semantic elements
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RangeCalendarDay

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RangeCalendarDay
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["RangeCalendarDay"]{0.7273, 1.0000, 0.7083, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, child, id, ref. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title RangeCalendarDay
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RangeCalendarDay: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipTrigger: [0.71, 0.65]
    CalendarDay: [0.66, 0.50]
    CalendarNextButton: [0.66, 0.57]
    CalendarPrevButton: [0.66, 0.57]
    DialogClose: [0.54, 0.57]
    ToolbarButton: [0.54, 0.65]
    NzButton: [0.52, 0.78]
    Chip.ClearButton: [0.51, 0.84]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TooltipTrigger](bits-ui-tooltiptrigger.md) | bits-ui | Svelte | 71.4 | Both are buttons. Both have a button that can react to hover, react to focus, take focus and be disabled. | Only this one has a button that can carry a label. Only TooltipTrigger has a button that can carry a description. |
| [CalendarDay](bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both are buttons. Both have a button that can take focus, carry a label, be disabled and show content. | Only this one has a button that can react to hover and react to focus. |
| [CalendarNextButton](bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, carry a label, be disabled and show content. | Only this one has a button that can react to hover and react to focus. |
| [CalendarPrevButton](bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, carry a label, be disabled and show content. | Only this one has a button that can react to hover and react to focus. |
| [DialogClose](bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has a button that can react to hover, react to focus and carry a label. Only DialogClose has a button that can respond to keys. |
| [ToolbarButton](bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has a button that can react to hover, react to focus and carry a label. Only ToolbarButton has a button that can respond to keys. |
| [NzButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has a button that can react to hover, react to focus and carry a label. Only NzButton has text in a button. |
| [Chip.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-chip-clearbutton.md) | @spark-ui/components | React | 82.8 | Both are buttons. Both have a button that can take focus, carry a label, be disabled and show content. | Only this one has a button that can react to hover, react to focus and be pressed. Only Chip.ClearButton has text that can be pressed, and has a button in text. |
