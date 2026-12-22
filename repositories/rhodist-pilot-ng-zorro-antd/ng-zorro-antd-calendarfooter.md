---
name: CalendarFooter
repository: rhodist-pilot/ng-zorro-antd
source: components/date-picker/calendar-footer.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 82.17
findings:
  - boolean input hygiene
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CalendarFooter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CalendarFooter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CalendarFooter"]{1.0000, 1.0000, 0.9143, 0.0000, 0.8308, 0.5952, 0.9167, 1.0000, 1.0000, 0.8000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: locale, showToday, showNow, hasTimePicker, isRange, okDisabled, disabledDate, extraFooter, rangeQuickSelector, onClickOk, onClickToday. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 113356 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 17647 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showToday / showNow. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["CalendarFooter"] --> u0["DateRangePopup"]
```

**Components built on CalendarFooter**

- [DateRangePopup](ng-zorro-antd-daterangepopup.md)

## Similarity

```mermaid
quadrantChart
    title CalendarFooter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CalendarFooter: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButton: [0.44, 0.16]
    DateRangePopup: [0.41, 0.37]
    NzCarousel: [0.39, 0.35]
    CalendarDay: [0.38, 0.17]
    CalendarNextButton: [0.38, 0.24]
    CalendarPrevButton: [0.38, 0.24]
    RepeatableIconButton: [0.37, 0.39]
    WaCopyButton: [0.36, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one has a list that can show content, and has a button in a list item and a list item in a list. Not found in this one: what it is for. |
| [DateRangePopup](ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both have a list that can show content, and have a button that can carry a label, be disabled and show content. | Only DateRangePopup can take focus, and has a list item that can react to hover. Not found in this one: what it is for. |
| [NzCarousel](ng-zorro-antd-nzcarousel.md) | ng-zorro-antd | Angular | 73.2 | Both have a button that can carry a label, show content and be pressed, and have a button in a list item. | Only this one has a list that can show content, and has a button that can be disabled. Only NzCarousel can take focus. Not found in either: what it is for. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one has a list that can show content, and has a button in a list item and a list item in a list. Only CalendarDay has a button that can take focus, and has room for content in a button and room for content. Not found in this one: what it is for. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one has a list that can show content, and has a button in a list item and a list item in a list. Only CalendarNextButton has a button that can take focus, and has room for content in a button and room for content. Not found in this one: what it is for. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one has a list that can show content, and has a button in a list item and a list item in a list. Only CalendarPrevButton has a button that can take focus, and has room for content in a button and room for content. Not found in this one: what it is for. |
| [RepeatableIconButton](../rhodist-pilot-spark-android/spark-repeatableiconbutton.md) | spark | Jetpack Compose | 75.8 | Both have a button that can carry a label, be disabled and be pressed. | Only this one has a list that can show content, has a button that can show content, and has a button in a list item. Not found in this one: what it is for. |
| [WaCopyButton](../rhodist-pilot-webawesome/awesome-me-webawesome-wacopybutton.md) | @awesome.me/webawesome | Lit | 70.5 | Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a list item in a list. Only WaCopyButton has a button that can be hidden, and has room for content in a button. Not found in this one: what it is for. |
