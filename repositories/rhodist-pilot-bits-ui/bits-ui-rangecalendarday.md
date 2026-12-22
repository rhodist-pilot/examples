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
rhodist version: source-28849daf2d67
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

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, id, ref. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
