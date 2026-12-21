---
name: NzInputOtp
repository: rhodist-pilot/ng-zorro-antd
source: components/input/input-otp.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 70.05
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - form field name
  - import hygiene
  - input documentation
  - labels from page
  - loading state handling
  - pluralization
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

# NzInputOtp

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzInputOtp
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzInputOtp"]{0.5625, 1.0000, 0.9333, 0.0000, 0.8308, 0.5952, 0.9167, 1.0000, 0.0000, 0.4000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzLength, nzSize, disabled, nzStatus, nzFormatter, nzMask. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 67560 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11697 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `input-otp.component.ts:200`: Do not use `new Array(singleArgument)`.

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: disabled. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzInputOtp
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzInputOtp: [0.93, 0.50] radius: 8, color: #1a7f37
    SlotTextArea: [0.66, 0.50]
    PinInput: [0.57, 0.53]
    NumberFieldInput: [0.51, 0.66]
    Stepper.Input: [0.51, 0.59]
    PasswordToggleFieldInput: [0.50, 0.58]
    TextField: [0.50, 0.66]
    FieldControl: [0.50, 0.73]
    Input: [0.50, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SlotTextArea](../ant-design-x/ant-design-x-slottextarea.md) | @ant-design/x | React | 70.3 | Both are text fields. Both have a text field that can react to pasting, respond to keys, react to focus and change a value. | Only this one has a text field that can limit its length. Only SlotTextArea can appear elsewhere on the page, and has a text field that can show content and take focus. |
| [PinInput](../rhodist-pilot-bits-ui/bits-ui-pininput.md) | bits-ui | Svelte | 71.9 | Both are text fields. Both have a text field that can react to pasting, limit its length, respond to keys and react to focus. | Only PinInput has a text field that can react to hover, check a pattern and ask for a kind of keyboard. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can react to pasting, respond to keys, react to focus and change a value. | Only this one has a text field that can limit its length. Only NumberFieldInput has a text field that can carry a label, be required and be marked invalid. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can react to pasting, respond to keys, react to focus and change a value. | Only this one has a text field that can limit its length. Only Stepper.Input has a text field that can carry a label, be required and be marked invalid. |
| [PasswordToggleFieldInput](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldinput.md) | @radix-ui/react-password-toggle-field | React | 74.9 | Both are text fields. Both have a text field that can react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting, limit its length and respond to keys. Only PasswordToggleFieldInput has a text field that can suggest entries. |
| [TextField](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 79.4 | Both are text fields. Both have a text field that can react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting, limit its length and respond to keys. Only TextField has a text field that can ask for a kind of keyboard. |
| [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field that can respond to keys, react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting and limit its length. Only FieldControl has a text field that can carry a label, work in a form and take focus when shown. |
| [Input](../mui-base-ui/base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field that can respond to keys, react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting and limit its length. Only Input has a text field that can carry a label, work in a form and take focus when shown. |
