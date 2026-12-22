---
name: Chip.ClearButton
repository: rhodist-pilot/spark-web
source: packages/components/src/chip/ChipClearButton.tsx
framework: React
written or installed: written
owner: none
score: 82.82
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Chip.ClearButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Chip.ClearButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Chip.ClearButton"]{1.0000, 1.0000, 0.9167, 0.5625, 0.7692, 0.1667, 0.9167, 0.8819, 1.0000, 0.6667, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: label, ref, children, tabIndex. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `ChipClearButton.tsx:43`: Expected expression to be used

### Impact

```mermaid
flowchart LR
  c["Chip.ClearButton"] --> u0["A11yChip"]
```

**Components built on Chip.ClearButton**

- [A11yChip](spark-a11ychip.md)

## Similarity

```mermaid
quadrantChart
    title Chip.ClearButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Chip.ClearButton: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarDay: [0.66, 0.16]
    CalendarNextButton: [0.66, 0.23]
    CalendarPrevButton: [0.66, 0.23]
    A11yChip: [0.60, 0.03]
    WaCopyButton: [0.57, 0.30]
    NzButton: [0.56, 0.43]
    RangeCalendarDay: [0.51, 0.16]
    IconButton: [0.51, 0.15]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both are buttons. Both have a button that can take focus, carry a label, be disabled and show content. | Only this one has text that can be pressed, and has a button in text. Only CalendarDay has a button that can be pressed, and has room for content. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, carry a label, be disabled and show content. | Only this one has text that can be pressed, and has a button in text. Only CalendarNextButton has a button that can be pressed, and has room for content. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, carry a label, be disabled and show content. | Only this one has text that can be pressed, and has a button in text. Only CalendarPrevButton has a button that can be pressed, and has room for content. |
| [A11yChip](spark-a11ychip.md) | spark | React | 52.9 | Both have a button that can take focus, carry a label and be disabled, and have text that can be pressed. | This one is a button and A11yChip is a region. Only this one has text. Only A11yChip has text that can show content, and has text in a region and room for content in text. |
| [WaCopyButton](../rhodist-pilot-webawesome/awesome-me-webawesome-wacopybutton.md) | @awesome.me/webawesome | Lit | 70.5 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can take focus. Only WaCopyButton has a button that can be hidden. |
| [NzButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both are buttons. Both can be pressed, and have a button that can take focus, be disabled and show content. | Only this one has a button that can carry a label, has text that can be pressed, and has a button in text. Only NzButton has a button that can be pressed, and has text in a button. |
| [RangeCalendarDay](../rhodist-pilot-bits-ui/bits-ui-rangecalendarday.md) | bits-ui | Svelte | 62.2 | Both are buttons. Both have a button that can take focus, carry a label, be disabled and show content. | Only this one has text that can be pressed, and has a button in text. Only RangeCalendarDay has a button that can react to hover, react to focus and be pressed. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can take focus, has text that can be pressed, and has a button in text. Only IconButton has a button that can be pressed. |
