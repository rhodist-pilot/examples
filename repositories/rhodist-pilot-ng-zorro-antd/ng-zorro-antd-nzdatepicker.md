---
name: NzDatePicker
repository: rhodist-pilot/ng-zorro-antd
source: components/date-picker/date-picker.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 73.53
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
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

# NzDatePicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzDatePicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzDatePicker"]{0.7692, 1.0000, 0.8014, 0.0000, 0.8308, 0.5952, 0.7042, 1.0000, 1.0000, 0.3788, 0.7000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzInline, nzAllowClear, nzAutoFocus, nzDisabled, nzInputReadOnly, nzOpen, nzDisabledDate, nzLocale, nzPlaceHolder, nzPopupStyle, nzDropdownClassName, nzSize, nzStatus, nzFormat, nzVariant, nzDateRender, nzDisabledTime, nzRenderExtraFooter, nzShowToday, nzMode, nzShowNow, nzRanges, nzDefaultPickerValue, nzSeparator, nzSuffixIcon, nzPrefix, nzBackdrop, nzId, nzPlacement, nzShowWeekNumber, onNzOnPanelChange, onNzOnCalendarChange, onNzOnOk, onNzOnOpenChange, nzShowTime. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 332.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 47.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 184.1 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **File size.** The component is 825 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 18 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input count.** The component takes 35 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzBackdrop, nzShowTime. Add a type to each one. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["date-range-popup"] --> c["NzDatePicker"]
  p1["nz-form-item-feedback-icon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzDatePicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzDatePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTimePicker: [0.67, 0.46]
    Selection: [0.52, 0.35]
    WaTagInput: [0.51, 0.54]
    Input: [0.47, 0.54]
    OneTimePasswordFieldInput: [0.46, 0.52]
    NzTransferList: [0.45, 0.48]
    Combobox.Input: [0.44, 0.60]
    ColorInputUnit: [0.43, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTimePicker](ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both are text fields. Both have a list item that can be pressed, and have a text field that can suggest entries, respond to keys and react to focus. | Only this one has a list item that can react to hover, and has a button that can carry a label and be disabled. |
| [Selection](../rhodist-pilot-naive-ui/naive-ui-selection.md) | naive-ui | Vue | 64.8 | Both are text fields. Both have a text field that can respond to keys, react to focus, be read-only and show a hint. | Only this one has a text field that can suggest entries, and has a button that can be disabled. Only Selection has a text field that can take focus when shown, and has text that can be disabled and carry a label. |
| [WaTagInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wataginput.md) | @awesome.me/webawesome | Lit | 76.0 | Both are text fields. Both have a text field that can suggest entries, respond to keys, react to focus and be read-only. | Only this one can appear elsewhere on the page, has a list item that can react to hover, and has a button that can be disabled. Only WaTagInput has a list that can carry a label, react to focus and respond to keys. |
| [Input](../react-component-input/rc-component-input-input.md) | @rc-component/input | React | 75.7 | Both are text fields. Both have a text field that can suggest entries, respond to keys and react to focus, and have a button that can carry a label. | Only this one has a list item that can react to hover and be pressed, and has a text field that can be pressed. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both are text fields. Both have a text field that can be pressed, suggest entries, respond to keys and react to focus. | Only this one has a list item that can react to hover and be pressed, and has a list that can show content. Only OneTimePasswordFieldInput has a text field that can check a pattern, carry a label and ask for a kind of keyboard. |
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 72.2 | Both are text fields. Both have a list item that can be pressed, and have a text field that can show a hint, be disabled and change a value. | Only this one has a list item that can react to hover, has a text field that can suggest entries, and has a list that can show content. Only NzTransferList has an image that can show an image or media and carry a label, and has an icon that can draw a picture. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can be pressed, respond to keys, react to focus and be read-only. | Only this one has a list item that can react to hover and be pressed, and has a text field that can suggest entries. Only Combobox.Input has a text field that can carry a label, carry a description and be marked invalid. |
| [ColorInputUnit](../rhodist-pilot-naive-ui/naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both are text fields. Both have a text field that can react to focus, be read-only, show a hint and be disabled. | Only this one has a text field that can suggest entries, and has a button that can carry a label and be disabled. Only ColorInputUnit has a text field that can scroll, set how many lines it shows and limit its length. |
