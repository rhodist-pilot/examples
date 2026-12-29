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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: label, ref, children, tabIndex. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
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
