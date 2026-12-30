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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzLength, nzSize, disabled, nzStatus, nzFormatter, nzMask. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 67.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 84.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `input-otp.component.ts:200`: Do not use `new Array(singleArgument)`.

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: disabled. Add a type to each one. _Effort: medium._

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
    TextField: [0.50, 0.69]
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
| [TextField](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 81.7 | Both are text fields. Both have a text field that can react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting, limit its length and respond to keys. Only TextField has a text field that can ask for a kind of keyboard. |
| [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field that can respond to keys, react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting and limit its length. Only FieldControl has a text field that can carry a label, work in a form and take focus when shown. |
| [Input](../mui-base-ui/base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field that can respond to keys, react to focus, change a value and hold a value. | Only this one has a text field that can react to pasting and limit its length. Only Input has a text field that can carry a label, work in a form and take focus when shown. |
