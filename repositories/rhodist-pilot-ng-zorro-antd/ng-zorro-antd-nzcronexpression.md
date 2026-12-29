---
name: NzCronExpression
repository: rhodist-pilot/ng-zorro-antd
source: components/cron-expression/cron-expression.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 68.23
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - few runtime dependencies
  - import hygiene
  - input documentation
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
rhodist version: source-104857db1256
---

# NzCronExpression

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCronExpression
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCronExpression"]{1.0000, 0.9000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.0000, 0.6000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzStatus, nzSize, nzType, nzCollapseDisable, nzExtra, nzSemantic, nzBorderless, nzDisabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 551.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 60.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 364.9 KB of code from outside its repository, mostly from luxon, cron-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzBorderless, nzDisabled. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-cron-expression-input"] --> c["NzCronExpression"]
  p1["nz-cron-expression-label"] --> c
  p2["nz-cron-expression-preview"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzCronExpression
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCronExpression: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCronExpressionInput: [0.49, 0.49]
    Input: [0.34, 0.69]
    FieldControl: [0.34, 0.76]
    ComboboxInput: [0.34, 0.69]
    NzTimePicker: [0.32, 0.55]
    SliderBubbleInput: [0.32, 0.56]
    InputForm: [0.31, 0.78]
    SparkTextEditor: [0.30, 0.75]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzCronExpressionInput](ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both have a text field that can work in a form, react to focus, be disabled and change a value. | Only this one can be pressed, has a list item that can show content, and has text that can show content. Not found in this one: what it is for. |
| [Input](../mui-base-ui/base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both have a text field that can work in a form, react to focus, be disabled and change a value. | Only this one can be pressed, has a list item that can show content, and has text that can show content. Only Input has a text field that can carry a label, take focus when shown and respond to keys. Not found in this one: what it is for. |
| [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both have a text field that can work in a form, react to focus, be disabled and change a value. | Only this one can be pressed, has a list item that can show content, and has text that can show content. Only FieldControl has a text field that can carry a label, take focus when shown and respond to keys. Not found in this one: what it is for. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both have a text field that can work in a form, react to focus, be disabled and change a value. | Only this one has a list item that can show content, and has a list item in a list and a list. Only ComboboxInput has a text field that can carry a label, be required and respond to keys. Not found in this one: what it is for. |
| [NzTimePicker](ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both have a text field that can react to focus, be disabled, change a value and hold a value. | Only this one has a text field that can work in a form. Only NzTimePicker has a text field that can suggest entries, respond to keys and be read-only. Not found in this one: what it is for. |
| [SliderBubbleInput](../rhodist-pilot-primitives/radix-ui-react-slider-sliderbubbleinput.md) | @radix-ui/react-slider | React | 71.9 | Both have a text field that can work in a form, change a value and hold a value. | Only this one has a list item that can show content, and has a text field that can react to focus and be disabled. Not found in this one: what it is for. |
| [InputForm](../rhodist-pilot-spark-android/spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both have a text field that can be disabled, change a value and hold a value, and have text that can show content. | Only this one has a text field that can work in a form and react to focus, and has a list item that can show content. Only InputForm has an image that can show an image or media and carry a label, and has text in a text field. Not found in this one: what it is for. |
| [SparkTextEditor](../rhodist-pilot-spark-ios/sparkcomponenttextinput-sparktexteditor.md) | SparkComponentTextInput | SwiftUI | 83.2 | Both have a text field that can react to focus, be disabled, change a value and hold a value. | Only this one has a text field that can work in a form, has a list item that can show content, and has text that can show content. Only SparkTextEditor has a text field that can carry a label and be hidden. Not found in this one: what it is for. |
