---
name: NzTimePickerPanel
repository: rhodist-pilot/ng-zorro-antd
source: components/time-picker/time-picker-panel.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 75.3
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzTimePickerPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTimePickerPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTimePickerPanel"]{1.0000, 1.0000, 0.7363, 0.0000, 0.8000, 0.5952, 0.8425, 1.0000, 0.8571, 0.0889, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzInDatePicker, nzAddOn, nzHideDisabledOptions, nzClearText, nzNowText, nzOkText, nzPlaceHolder, nzUse12Hours, nzDefaultOpenValue, onClosePanel, nzAllowEmpty, nzDisabledHours, nzDisabledMinutes, nzDisabledSeconds, format, nzHourStep, nzMinuteStep, nzSecondStep. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 14 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 153.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 24.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzHideDisabledOptions, nzUse12Hours. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 522 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `time-picker-panel.component.ts:40`: Do not use `new Array(singleArgument)`.

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["NzTimePickerPanel"] --> u0["InnerPopup"]
  c --> u1["NzTimePicker"]
```

**Components built on NzTimePickerPanel**

- [InnerPopup](ng-zorro-antd-innerpopup.md)
- [NzTimePicker](ng-zorro-antd-nztimepicker.md)

## Similarity

```mermaid
quadrantChart
    title NzTimePickerPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTimePickerPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    InnerPopup: [0.45, 0.37]
    NzCarousel: [0.41, 0.47]
    CommandGridDemo: [0.31, 0.20]
    ToastAction: [0.31, 0.67]
    CalendarFooter: [0.31, 0.61]
    ThemeSwitcher: [0.31, 0.31]
    AppearExample: [0.31, 0.12]
    LinkPreviewForceMountTest: [0.31, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InnerPopup](ng-zorro-antd-innerpopup.md) | ng-zorro-antd | Angular | 67.3 | Both have a list item that can be pressed, have a button that can show content and be pressed, and have a button in a list item. | Only InnerPopup can react to hover. Not found in either: what it is for. |
| [NzCarousel](ng-zorro-antd-nzcarousel.md) | ng-zorro-antd | Angular | 73.2 | Both have a list item that can be pressed, have a button that can show content and be pressed, and have a button in a list item. | Only NzCarousel can take focus, and has a button that can carry a label. Not found in either: what it is for. |
| [CommandGridDemo](../rhodist-pilot-bits-ui/docs-commandgriddemo.md) | docs | Svelte | 57.1 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only CommandGridDemo has a button. Not found in either: what it is for. |
| [ToastAction](../mui-base-ui/base-ui-react-toastaction.md) | @base-ui/react | React | 85.5 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only ToastAction has a button. Not found in this one: what it is for. |
| [CalendarFooter](ng-zorro-antd-calendarfooter.md) | ng-zorro-antd | Angular | 82.2 | Both have a button that can show content and be pressed, and have a button in a list item and a list item in a list. | Only CalendarFooter has a button that can carry a label and be disabled. Not found in either: what it is for. |
| [ThemeSwitcher](../rhodist-pilot-bits-ui/docs-themeswitcher.md) | docs | Svelte | 64.1 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only ThemeSwitcher has a button and text. Not found in either: what it is for. |
| [AppearExample](../rhodist-pilot-headlessui/playground-react-appearexample.md) | playground-react | React | 52.7 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only AppearExample has a button, text and room for content. Not found in either: what it is for. |
| [LinkPreviewForceMountTest](../rhodist-pilot-bits-ui/tests-linkpreviewforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only LinkPreviewForceMountTest has a button in a main and a main. Not found in this one: what it is for. |
