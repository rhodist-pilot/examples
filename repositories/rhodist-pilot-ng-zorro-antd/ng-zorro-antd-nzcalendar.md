---
name: NzCalendar
repository: rhodist-pilot/ng-zorro-antd
source: components/calendar/calendar.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 65.36
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - loading state handling
  - null tolerance
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzCalendar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCalendar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzCalendar"]{1.0000, 0.7947, 0.0220, 0.3077, 0.5952, 0.9000, 1.0000, 0.2308, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: nzMode, nzValue, nzDisabledDate, onNzModeChange, onNzPanelChange, onNzSelectChange, onNzValueChange, nzDateFullCell, nzMonthCell, nzMonthFullCell, nzCustomHeader, nzFullscreen. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 475.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 67.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzFullscreen. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-calendar-header"] --> c["NzCalendar"]
```

## Similarity

```mermaid
quadrantChart
    title NzCalendar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCalendar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelect: [0.50, 0.35]
    NzCalendarHeader: [0.50, 0.47]
    NzPaginationOptions: [0.50, 0.55]
    NzCascader: [0.47, 0.55]
    NzTreeSelect: [0.44, 0.57]
    NzSelectTopControl: [0.42, 0.54]
    NzSelectSearch: [0.32, 0.55]
    InputForm: [0.30, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSelect](ng-zorro-antd-nzselect.md) | ng-zorro-antd | Angular | 56.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Not found in either: what it is for. |
| [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) | ng-zorro-antd | Angular | 63.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Not found in either: what it is for. |
| [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has text and room for content. Not found in this one: what it is for. |
| [NzCascader](ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can respond to keys. Only NzCascader can take focus. Not found in this one: what it is for. |
| [NzTreeSelect](ng-zorro-antd-nztreeselect.md) | ng-zorro-antd | Angular | 69.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover. Only NzTreeSelect can take drag and drop and be hidden. Not found in either: what it is for. |
| [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) | ng-zorro-antd | Angular | 67.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover and appear elsewhere on the page, and has an image that can show an image or media. Not found in either: what it is for. |
| [NzSelectSearch](ng-zorro-antd-nzselectsearch.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover, has text that can be pressed, and has an image that can show an image or media. Not found in this one: what it is for. |
| [InputForm](../rhodist-pilot-spark-android/spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one can react to hover, and has a text field that can suggest entries and take focus when shown. Not found in this one: what it is for. |
