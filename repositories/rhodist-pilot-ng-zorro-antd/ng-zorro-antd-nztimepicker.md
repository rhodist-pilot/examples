---
name: NzTimePicker
repository: rhodist-pilot/ng-zorro-antd
source: components/time-picker/time-picker.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 71.1
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - labels from page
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
rhodist version: source-104857db1256
---

# NzTimePicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTimePicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTimePicker"]{0.6316, 1.0000, 0.7733, 0.0000, 0.8000, 0.5952, 0.8506, 1.0000, 1.0000, 0.4033, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzId, nzSize, nzStatus, nzVariant, nzHourStep, nzMinuteStep, nzSecondStep, nzClearText, nzNowText, nzOkText, nzPopupClassName, nzPlaceHolder, nzAddOn, nzDefaultOpenValue, nzDisabledHours, nzDisabledMinutes, nzDisabledSeconds, nzFormat, nzOpen, nzUse12Hours, nzSuffixIcon, onNzOpenChange, nzHideDisabledOptions, nzAllowEmpty, nzDisabled, nzAutoFocus, nzBackdrop, nzInputReadOnly, nzPrefix, nzNeedConfirm, nzPlacement. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 196.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 30.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 184.1 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input count.** The component takes 31 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzPlaceHolder, nzOpen, nzHideDisabledOptions, nzDisabled, nzAutoFocus, nzBackdrop. Add a type to each one. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 17 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 493 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-form-item-feedback-icon"] --> c["NzTimePicker"]
  p1["nz-time-picker-panel"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzTimePicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTimePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    NzDatePicker: [0.67, 0.54]
    WaTagInput: [0.56, 0.58]
    Input: [0.53, 0.58]
    Selection: [0.51, 0.39]
    OneTimePasswordFieldInput: [0.50, 0.56]
    NzTransferList: [0.50, 0.51]
    Combobox.Input: [0.48, 0.64]
    ComboboxInput: [0.46, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzDatePicker](ng-zorro-antd-nzdatepicker.md) | ng-zorro-antd | Angular | 73.5 | Both are text fields. Both have a list item that can be pressed, and have a text field that can suggest entries, respond to keys and react to focus. | Only NzDatePicker has a list item that can react to hover, and has a button that can carry a label and be disabled. |
| [WaTagInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wataginput.md) | @awesome.me/webawesome | Lit | 76.0 | Both are text fields. Both have a text field that can suggest entries, respond to keys, react to focus and be read-only. | Only this one can appear elsewhere on the page. Only WaTagInput has a list that can carry a label, react to focus and respond to keys. |
| [Input](../react-component-input/rc-component-input-input.md) | @rc-component/input | React | 75.7 | Both are text fields. Both have a text field that can suggest entries, respond to keys, react to focus and change a value. | Only this one has a list item that can be pressed, and has a text field that can be read-only and show a hint. Only Input has a button that can carry a label. |
| [Selection](../rhodist-pilot-naive-ui/naive-ui-selection.md) | naive-ui | Vue | 64.8 | Both are text fields. Both have a text field that can respond to keys, react to focus, be read-only and show a hint. | Only this one has a text field that can suggest entries. Only Selection has a text field that can take focus when shown, and has text that can be disabled and carry a label. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both are text fields. Both have a text field that can suggest entries, respond to keys, react to focus and be read-only. | Only this one can appear elsewhere on the page, has a list item that can be pressed, and has a button that can show content. Only OneTimePasswordFieldInput has a text field that can check a pattern, carry a label and ask for a kind of keyboard. |
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 71.4 | Both are text fields. Both have a list item that can be pressed, and have a text field that can show a hint, be disabled and change a value. | Only this one has a text field that can suggest entries, respond to keys and react to focus. Only NzTransferList has an image that can show an image or media and carry a label, and has an icon that can draw a picture. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can respond to keys, react to focus, be read-only and show a hint. | Only this one has a list item that can be pressed, has a text field that can suggest entries, and has text that can be pressed. Only Combobox.Input has a text field that can carry a label, carry a description and be marked invalid. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can respond to keys, react to focus, be read-only and be disabled. | Only this one has a list item that can be pressed, and has a text field that can suggest entries and show a hint. Only ComboboxInput has a text field that can carry a label, work in a form and be required. |
