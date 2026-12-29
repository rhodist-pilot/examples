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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: isRange, inline, showWeek, locale, disabledDate, disabledTime, showToday, showNow, showTime, extraFooter, ranges, dateRender, panelMode, defaultPickerValue, dir, format, onPanelModeChange, onCalendarChange, onResultOk. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 288.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 41.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 19 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showWeek / showToday / showNow. Combine them into a single input that lists the options. _Effort: large._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 460 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
