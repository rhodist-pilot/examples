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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzInDatePicker, nzAddOn, nzHideDisabledOptions, nzClearText, nzNowText, nzOkText, nzPlaceHolder, nzUse12Hours, nzDefaultOpenValue, onClosePanel, nzAllowEmpty, nzDisabledHours, nzDisabledMinutes, nzDisabledSeconds, format, nzHourStep, nzMinuteStep, nzSecondStep. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 14 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 153044 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 24206 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzHideDisabledOptions, nzUse12Hours. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 522 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `time-picker-panel.component.ts:40`: Do not use `new Array(singleArgument)`.

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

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
    ToastAction: [0.31, 0.64]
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
| [ToastAction](../mui-base-ui/base-ui-react-toastaction.md) | @base-ui/react | React | 84.0 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only ToastAction has a button. Not found in this one: what it is for. |
| [CalendarFooter](ng-zorro-antd-calendarfooter.md) | ng-zorro-antd | Angular | 82.2 | Both have a button that can show content and be pressed, and have a button in a list item and a list item in a list. | Only CalendarFooter has a button that can carry a label and be disabled. Not found in either: what it is for. |
| [ThemeSwitcher](../rhodist-pilot-bits-ui/docs-themeswitcher.md) | docs | Svelte | 64.1 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only ThemeSwitcher has a button and text. Not found in either: what it is for. |
| [AppearExample](../rhodist-pilot-headlessui/playground-react-appearexample.md) | playground-react | React | 52.7 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only AppearExample has a button, text and room for content. Not found in either: what it is for. |
| [LinkPreviewForceMountTest](../rhodist-pilot-bits-ui/tests-linkpreviewforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only LinkPreviewForceMountTest has a button in a main and a main. Not found in this one: what it is for. |
