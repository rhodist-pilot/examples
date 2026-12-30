---
name: NzColorPicker
repository: rhodist-pilot/ng-zorro-antd
source: components/color-picker/color-picker.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 66.46
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - keyboard operability
  - loading state handling
  - pluralization
  - semantic elements
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzColorPicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzColorPicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzColorPicker"]{0.3333, 1.0000, 0.9000, 0.0000, 0.6000, 0.5952, 0.9167, 1.0000, 0.8000, 0.4000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzFormat, nzValue, nzSize, nzDefaultValue, nzTrigger, nzTitle, nzFlipFlop, nzShowText, nzOpen, nzAllowClear, nzDisabled, nzDisabledAlpha, nzPresets, onNzOnChange, onNzOnFormatChange, onNzOnClear, onNzOnOpenChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 419.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 60.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 37.7 KB of code from outside its repository, mostly from @ctrl/tinycolor. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ng-antd-color-picker"] --> c["NzColorPicker"]
  p1["nz-color-block"] --> c
  p2["nz-color-format"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzColorPicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzColorPicker: [0.93, 0.50] radius: 8, color: #1a7f37
    NzColorFormat: [0.55, 0.56]
    NzInputNumber: [0.39, 0.60]
    InputNumber: [0.32, 0.65]
    WaNumberInput: [0.31, 0.67]
    NzCascader: [0.25, 0.53]
    NzCalendar: [0.25, 0.48]
    NzCalendarHeader: [0.25, 0.45]
    NzSelect: [0.25, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzColorFormat](ng-zorro-antd-nzcolorformat.md) | ng-zorro-antd | Angular | 70.3 | Both have a number field that can scroll, show a hint, suggest entries and be disabled. | Only this one has a button that can open and close. Not found in this one: what it is for. |
| [NzInputNumber](ng-zorro-antd-nzinputnumber.md) | ng-zorro-antd | Angular | 72.3 | Both have a number field that can scroll, show a hint, suggest entries and be disabled. | Only this one has a text field that can suggest entries and take focus when shown, and has a button that can open and close. Not found in this one: what it is for. |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 75.3 | Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | Only this one has a number field that can scroll and show a hint, and has a text field that can suggest entries. Only InputNumber can react to focus. Not found in this one: what it is for. |
| [WaNumberInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberinput.md) | @awesome.me/webawesome | Lit | 76.5 | Both have a number field that can show a hint, suggest entries, be disabled and be read-only. | Only this one has a number field that can scroll, has a text field that can suggest entries, and has a button that can open and close. Only WaNumberInput has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Not found in this one: what it is for. |
| [NzCascader](ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has a number field that can scroll, show a hint and suggest entries. Not found in this one: what it is for. |
| [NzCalendar](ng-zorro-antd-nzcalendar.md) | ng-zorro-antd | Angular | 65.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has a number field that can scroll, show a hint and suggest entries. Not found in either: what it is for. |
| [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) | ng-zorro-antd | Angular | 63.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has a number field that can scroll, show a hint and suggest entries. Not found in either: what it is for. |
| [NzSelect](ng-zorro-antd-nzselect.md) | ng-zorro-antd | Angular | 56.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has a number field that can scroll, show a hint and suggest entries. Not found in either: what it is for. |
