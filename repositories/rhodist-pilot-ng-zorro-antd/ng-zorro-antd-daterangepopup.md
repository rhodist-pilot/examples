---
name: DateRangePopup
repository: rhodist-pilot/ng-zorro-antd
source: components/date-picker/date-range-popup.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 74.35
findings:
  - boolean input hygiene
  - changelog
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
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
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DateRangePopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DateRangePopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["DateRangePopup"]{1.0000, 1.0000, 0.6896, 0.0000, 0.8308, 0.5952, 0.7056, 1.0000, 0.8000, 0.1818, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isRange, inline, showWeek, locale, disabledDate, disabledTime, showToday, showNow, showTime, extraFooter, ranges, dateRender, panelMode, defaultPickerValue, dir, format, onPanelModeChange, onCalendarChange, onResultOk. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 288578 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 41289 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 19 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showWeek / showToday / showNow. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 460 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["calendar-footer"] --> c["DateRangePopup"]
  p1["inner-popup"] --> c
  c --> u0["NzDatePicker"]
```

**Components built on DateRangePopup**

- [NzDatePicker](ng-zorro-antd-nzdatepicker.md)

## Similarity

```mermaid
quadrantChart
    title DateRangePopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DateRangePopup: [0.93, 0.50] radius: 8, color: #1a7f37
    ListItem: [0.51, 0.62]
    Toast · svelte-sonner: [0.46, 0.42]
    NzPaginationItem: [0.43, 0.56]
    CalendarFooter: [0.41, 0.63]
    Toast · radix-ui/react-toast: [0.39, 0.45]
    FileUpload.RejectedFile: [0.37, 0.59]
    ProgressTracker.Step: [0.37, 0.66]
    Pagination.FirstPageTrigger: [0.36, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ListItem](../rhodist-pilot-ant-design/antd-components-transfer-listitem-listitem.md) | antd | React | 81.8 | Both are list items. Both can react to hover, and have a button that can carry a label, be disabled and be pressed. | Only this one can take focus, and has a list item that can react to hover and be pressed. Only ListItem has a list item that can carry a label. |
| [Toast · svelte-sonner](../wobsoriano-svelte-sonner/svelte-sonner-toast.md) | svelte-sonner | Svelte | 69.7 | Both are list items. Both have a list item that can react to hover and be pressed, and have a button that can carry a label and show content. | Only this one has a list that can show content, has a button that can be disabled, and has text that can show content. Only Toast · svelte-sonner has a list item that can announce changes and take drag and drop. |
| [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both have a list item that can be pressed, have a button that can carry a label and be disabled, and have a button in a list item. | Only this one has a list item that can react to hover, has a list that can show content, and has a button that can show content. Only NzPaginationItem has a list item that can carry a label. |
| [CalendarFooter](ng-zorro-antd-calendarfooter.md) | ng-zorro-antd | Angular | 82.2 | Both have a list that can show content, and have a button that can carry a label, be disabled and show content. | Only this one can take focus, and has a list item that can react to hover. Not found in CalendarFooter: what it is for. |
| [Toast · @radix-ui/react-toast](../rhodist-pilot-primitives/radix-ui-react-toast-toast.md) | @radix-ui/react-toast | React | 71.5 | Both are list items. Both can take focus, have a list item that can react to hover and be pressed, and have text that can show content. | Only this one has a list that can show content, and has a button that can carry a label and be disabled. Only Toast · @radix-ui/react-toast can appear elsewhere on the page, and has a list item that can respond to keys. |
| [FileUpload.RejectedFile](../rhodist-pilot-spark-web/spark-ui-components-fileupload-rejectedfile.md) | @spark-ui/components | React | 80.0 | Both are list items. Both have a button that can be disabled, show content and be pressed, and have text that can show content. | Only this one has a list item that can react to hover and be pressed, and has a button that can carry a label. Only FileUpload.RejectedFile can be hidden, and has a button that can announce changes and show that it is busy. |
| [ProgressTracker.Step](../rhodist-pilot-spark-web/spark-ui-components-progresstracker-step.md) | @spark-ui/components | React | 83.7 | Both are list items. Both have a button that can carry a label, be disabled and be pressed, and have a button in a list item. | Only this one has a list item that can react to hover and be pressed, and has a list that can show content. Only ProgressTracker.Step has a list item that can mark the current item. |
| [Pagination.FirstPageTrigger](../rhodist-pilot-spark-web/spark-ui-components-pagination-firstpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can be disabled, show content and be pressed, and have text that can show content. | Only this one has a list item that can react to hover and be pressed, and has a button that can carry a label. Only Pagination.FirstPageTrigger has a button that can announce changes and show that it is busy, and has a link that can go somewhere. |
