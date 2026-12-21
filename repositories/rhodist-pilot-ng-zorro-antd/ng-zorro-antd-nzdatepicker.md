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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzInline, nzAllowClear, nzAutoFocus, nzDisabled, nzInputReadOnly, nzOpen, nzDisabledDate, nzLocale, nzPlaceHolder, nzPopupStyle, nzDropdownClassName, nzSize, nzStatus, nzFormat, nzVariant, nzDateRender, nzDisabledTime, nzRenderExtraFooter, nzShowToday, nzMode, nzShowNow, nzRanges, nzDefaultPickerValue, nzSeparator, nzSuffixIcon, nzPrefix, nzBackdrop, nzId, nzPlacement, nzShowWeekNumber, onNzOnPanelChange, onNzOnCalendarChange, onNzOnOk, onNzOnOpenChange, nzShowTime. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 332893 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 47560 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 184.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **File size.** The component is 825 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the 18 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input count.** The component takes 35 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzBackdrop, nzShowTime. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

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
    NzTransferList: [0.45, 0.46]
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
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 71.4 | Both are text fields. Both have a list item that can be pressed, and have a text field that can show a hint, be disabled and change a value. | Only this one has a list item that can react to hover, has a text field that can suggest entries, and has a list that can show content. Only NzTransferList has an image that can show an image or media and carry a label, and has an icon that can draw a picture. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can be pressed, respond to keys, react to focus and be read-only. | Only this one has a list item that can react to hover and be pressed, and has a text field that can suggest entries. Only Combobox.Input has a text field that can carry a label, carry a description and be marked invalid. |
| [ColorInputUnit](../rhodist-pilot-naive-ui/naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both are text fields. Both have a text field that can react to focus, be read-only, show a hint and be disabled. | Only this one has a text field that can suggest entries, and has a button that can carry a label and be disabled. Only ColorInputUnit has a text field that can scroll, set how many lines it shows and limit its length. |
