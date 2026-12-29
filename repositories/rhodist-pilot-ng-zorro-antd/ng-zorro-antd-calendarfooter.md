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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: locale, showToday, showNow, hasTimePicker, isRange, okDisabled, disabledDate, extraFooter, rangeQuickSelector, onClickOk, onClickToday. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 113.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 17.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: showToday / showNow. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
