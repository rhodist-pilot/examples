---
name: Button
repository: rhodist-pilot/known-components
source: calibration-swiftui/Sources/AcmeButton/Button.swift
framework: SwiftUI
written or installed: written
owner: none
score: 91.98
findings:
  - edge case coverage
  - input naming
  - interaction tests
  - style overrides
  - token resolution safety
  - visual regression baseline
very similar components: none
component version: unknown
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.0000, 0.9869, 0.9048, 1.0000, 0.6000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot), icon (slot). _Effort: large._

#### Design Token Compliance

- **Token resolution safety.** 2 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · AcmeButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · acme-button: [0.72, 0.54]
    AcmeButton: [0.68, 0.37]
    Button · AcmeButtonUIKit: [0.63, 0.49]
    RepeatableIconButton: [0.50, 0.23]
    CalendarDay: [0.50, 0.03]
    CalendarNextButton: [0.50, 0.08]
    CalendarPrevButton: [0.50, 0.08]
    ProgressTrackerUIControl: [0.49, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button · acme-button](acme-button-button.md) | acme-button | Jetpack Compose | 94.1 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, carry a label and be disabled. | Only Button · acme-button has an image that can show an image or media and carry a label, and has an image in a button. |
| [AcmeButton](../rhodist-pilot-acme-ios/acmeui-acmebutton.md) | AcmeUI | SwiftUI | 83.9 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, be disabled and be pressed. | Only this one has a button that can carry a label, and has room for content in a button. Only AcmeButton has text that can show content, and has text in a button. |
| [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) | AcmeButtonUIKit | UIKit | 91.1 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, carry a label and be disabled. | Only this one can appear only sometimes, and has room for content in a button. Only Button · AcmeButtonUIKit has an image that can be hidden and show an image or media, and has text that can show content. |
| [RepeatableIconButton](../rhodist-pilot-spark-android/spark-repeatableiconbutton.md) | spark | Jetpack Compose | 75.8 | Both are buttons. Both have a button that can carry a label, be disabled and be pressed. | Only this one can appear only sometimes, has a progress bar that can be hidden, and has a button that can describe its value in words. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label, be disabled and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words. Only CalendarDay has a button that can take focus and show content, and has room for content. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label, be disabled and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words. Only CalendarNextButton has a button that can take focus and show content, and has room for content. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label, be disabled and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words. Only CalendarPrevButton has a button that can take focus and show content, and has room for content. |
| [ProgressTrackerUIControl](../rhodist-pilot-spark-ios/spark-progresstrackeruicontrol.md) | Spark | UIKit | 85.9 | Both are buttons. Both have a button that can describe its value in words, carry a label and be pressed. | Only this one can appear only sometimes, has a progress bar that can be hidden, and has a button that can be disabled. Only ProgressTrackerUIControl has a button that can be selected and show content. |
