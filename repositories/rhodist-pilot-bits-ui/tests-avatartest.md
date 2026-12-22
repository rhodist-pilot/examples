---
name: AvatarTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/avatar/avatar-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 77.13
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# AvatarTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AvatarTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["AvatarTest"]{1.0000, 1.0000, 0.7500, 0.0000, 0.7692, 1.0000, 1.0000, 1.0000, 0.0000, 0.7500, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: src. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Avatar.Fallback"] --> c["AvatarTest"]
  p1["Avatar.Image"] --> c
  p2["Avatar.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title AvatarTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AvatarTest: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarTest: [0.69, 0.41]
    DateFieldTest: [0.69, 0.38]
    DatePickerTest: [0.69, 0.41]
    DateRangePickerTest: [0.69, 0.39]
    RangeCalendarTest: [0.69, 0.38]
    TimeFieldTest: [0.69, 0.38]
    LinkPreviewTest: [0.60, 0.39]
    MeterTest: [0.60, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarTest](tests-calendartest.md) | tests | Svelte | 71.6 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only CalendarTest can appear only sometimes and show content. |
| [DateFieldTest](tests-datefieldtest.md) | tests | Svelte | 70.1 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only DateFieldTest can appear only sometimes and show content. |
| [DatePickerTest](tests-datepickertest.md) | tests | Svelte | 72.0 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only DatePickerTest can appear only sometimes and show content. |
| [DateRangePickerTest](tests-daterangepickertest.md) | tests | Svelte | 70.6 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only DateRangePickerTest can appear only sometimes and show content. |
| [RangeCalendarTest](tests-rangecalendartest.md) | tests | Svelte | 70.1 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only RangeCalendarTest can appear only sometimes and show content. |
| [TimeFieldTest](tests-timefieldtest.md) | tests | Svelte | 70.1 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only TimeFieldTest can appear only sometimes and show content. |
| [LinkPreviewTest](tests-linkpreviewtest.md) | tests | Svelte | 70.8 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only LinkPreviewTest has a button that can show content. |
| [MeterTest](tests-metertest.md) | tests | Svelte | 75.2 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only MeterTest has a button that can show content. |
