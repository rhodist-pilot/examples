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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzSize, nzStatus, nzVariant, nzHourStep, nzMinuteStep, nzSecondStep, nzClearText, nzNowText, nzOkText, nzPopupClassName, nzPlaceHolder, nzAddOn, nzDefaultOpenValue, nzDisabledHours, nzDisabledMinutes, nzDisabledSeconds, nzFormat, nzOpen, nzUse12Hours, nzSuffixIcon, onNzOpenChange, nzHideDisabledOptions, nzAllowEmpty, nzDisabled, nzAutoFocus, nzBackdrop, nzInputReadOnly, nzPrefix, nzNeedConfirm, nzPlacement. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 195999 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 30214 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 184.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input count.** The component takes 31 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzPlaceHolder, nzOpen, nzHideDisabledOptions, nzDisabled, nzAutoFocus, nzBackdrop. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 17 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 493 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
