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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: activeDate, endPanelMode, panelMode, showWeek, locale, showTimePicker, timeOptions, disabledDate, dateRender, selectedValue, hoverValue, value, partType, format, onPanelChange, onHeaderChange, onSelectDate, onSelectTime, onCellHover. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showWeek / showTimePicker. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 19 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 257081 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 36960 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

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
