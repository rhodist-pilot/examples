---
name: NzTransfer
repository: rhodist-pilot/ng-zorro-antd
source: components/transfer/transfer.component.ts
framework: Angular
written or installed: written
owner: "@Ricbet"
score: 74.17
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
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
  - small files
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

# NzTransfer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTransfer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTransfer"]{1.0000, 1.0000, 0.7399, 0.0000, 0.6000, 0.5952, 0.8953, 1.0000, 0.8000, 0.2956, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzDisabled, nzDataSource, nzTitles, nzOperations, nzListStyle, nzShowSelectAll, nzItemUnit, nzItemsUnit, nzCanMove, nzRenderList, nzRender, nzFooter, nzShowSearch, nzFilterOption, nzSearchPlaceholder, nzNotFoundContent, nzTargetKeys, nzSelectedKeys, nzStatus, nzOneWay, onNzChange, onNzSearchChange, onNzSelectChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 226.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 35.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzDisabled, nzShowSelectAll, nzShowSearch. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 9 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 377 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-transfer-list"] --> c["NzTransfer"]
```

## Similarity

```mermaid
quadrantChart
    title NzTransfer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTransfer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTransferList: [0.58, 0.45]
    Input: [0.33, 0.70]
    InputForm: [0.33, 0.68]
    SparkStepperInput: [0.33, 0.48]
    NzCascader: [0.32, 0.41]
    NzTimePicker: [0.32, 0.45]
    Mentions: [0.31, 0.45]
    Editable: [0.31, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 71.4 | Both have a list item that can be pressed and show content, and have a text field that can show a hint and be disabled. | Only this one has a button that can be disabled, and has text in a button. Not found in this one: what it is for. |
| [Input](../rhodist-pilot-spark-android/spark-input.md) | spark | Jetpack Compose | 85.9 | Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one has a list item that can show content, has a text field that can show a hint, and has a button that can take focus. Not found in this one: what it is for. |
| [InputForm](../rhodist-pilot-spark-android/spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one has a list item that can show content, has a text field that can show a hint, and has a button that can take focus. Not found in this one: what it is for. |
| [SparkStepperInput](../rhodist-pilot-spark-android/spark-sparkstepperinput.md) | spark | Jetpack Compose | 73.0 | Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one has a list item that can show content, has a text field that can show a hint, and has a button that can take focus. Not found in this one: what it is for. |
| [NzCascader](ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both have a list item that can be pressed, and have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can show a hint, and has a button that can be disabled. Only NzCascader has a list item that can react to hover, and has a text field that can suggest entries and take focus when shown. Not found in this one: what it is for. |
| [NzTimePicker](ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both have a list item that can be pressed, and have a text field that can show a hint, be disabled and change a value. | Only this one has an image that can show an image or media and carry a label, and has a button that can be disabled. Only NzTimePicker has a text field that can suggest entries, respond to keys and react to focus. Not found in this one: what it is for. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can be disabled, change a value and hold a value, and have a button that can take focus. | Only this one has a list item that can be pressed, has a text field that can show a hint, and has an image that can show an image or media. Only Mentions has a text field that can show content, and has a button that can carry a label. Not found in either: what it is for. |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 73.9 | Both have a text field that can be disabled, change a value and hold a value, and have a button that can take focus. | Only this one has a list item that can be pressed, has a text field that can show a hint, and has an image that can show an image or media. Only Editable has a text field that can show content, and has a button that can carry a label. Not found in this one: what it is for. |
