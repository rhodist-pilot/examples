---
name: InnerPopup
repository: rhodist-pilot/ng-zorro-antd
source: components/date-picker/inner-popup.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 67.3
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
  - null tolerance
  - pluralization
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

# InnerPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InnerPopup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["InnerPopup"]{1.0000, 0.5750, 0.0000, 0.8308, 0.5952, 0.9000, 1.0000, 0.0000, 0.3125, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: activeDate, endPanelMode, panelMode, showWeek, locale, showTimePicker, timeOptions, disabledDate, dateRender, selectedValue, hoverValue, value, partType, format, onPanelChange, onHeaderChange, onSelectDate, onSelectTime, onCellHover. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: showWeek / showTimePicker. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 19 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 257.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 37.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-time-picker-panel"] --> c["InnerPopup"]
  c --> u0["DateRangePopup"]
```

**Components built on InnerPopup**

- [DateRangePopup](ng-zorro-antd-daterangepopup.md)

## Similarity

```mermaid
quadrantChart
    title InnerPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InnerPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTimePickerPanel: [0.45, 0.63]
    NzCarousel: [0.37, 0.60]
    NzTabNavOperation: [0.32, 0.63]
    DateRangePopup: [0.32, 0.62]
    NzTableFilter: [0.32, 0.53]
    Notification: [0.31, 0.66]
    PurePanel · antd: [0.31, 0.51]
    PurePanel · antd: [0.31, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) | ng-zorro-antd | Angular | 75.3 | Both have a list item that can be pressed, have a button that can show content and be pressed, and have a button in a list item. | Only this one can react to hover. Not found in either: what it is for. |
| [NzCarousel](ng-zorro-antd-nzcarousel.md) | ng-zorro-antd | Angular | 73.2 | Both have a list item that can be pressed, have a button that can show content and be pressed, and have a button in a list item. | Only this one can react to hover. Only NzCarousel can take focus, and has a button that can carry a label. Not found in either: what it is for. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both can react to hover, have a list item that can be pressed, have a button that can be pressed, and have a list item in a list. | Only this one has a button in a list item. Only NzTabNavOperation has a button that can be hidden and take focus. Not found in this one: what it is for. |
| [DateRangePopup](ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both can react to hover, have a list item that can be pressed, and have a button that can show content and be pressed. | Only DateRangePopup can take focus, and has a button that can carry a label and be disabled. Not found in this one: what it is for. |
| [NzTableFilter](ng-zorro-antd-nztablefilter.md) | ng-zorro-antd | Angular | 69.2 | Both can react to hover, have a list item that can be pressed, and have a button that can show content and be pressed. | Only NzTableFilter has text that can change a value and hold a value, and has a button that can be disabled. Not found in either: what it is for. |
| [Notification](../react-component-notification/rc-component-notification-notification.md) | @rc-component/notification | React | 76.7 | Both can react to hover and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item in a list. Only Notification has a button that can carry a label. Not found in either: what it is for. |
| [PurePanel · antd](../rhodist-pilot-ant-design/antd-components-message-purepanel-purepanel.md) | antd | React | 67.9 | Both can react to hover and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item in a list. Only PurePanel · antd has a button that can carry a label. Not found in either: what it is for. |
| [PurePanel · antd](../rhodist-pilot-ant-design/antd-components-notification-purepanel-purepanel.md) | antd | React | 71.8 | Both can react to hover and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a list item in a list. Only PurePanel · antd has a button that can carry a label. Not found in either: what it is for. |
