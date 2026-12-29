---
name: NzTransferList
repository: rhodist-pilot/ng-zorro-antd
source: components/transfer/transfer-list.component.ts
framework: Angular
written or installed: written
owner: "@Ricbet"
score: 71.41
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - null tolerance
  - pluralization
  - semantic elements
  - state coverage
  - translatable text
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

# NzTransferList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTransferList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTransferList"]{0.8077, 1.0000, 0.7786, 0.0000, 0.6000, 0.5952, 0.9167, 1.0000, 0.6000, 0.5200, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: direction, titleText, showSelectAll, dataSource, itemUnit, itemsUnit, filter, oneWay, disabled, showSearch, searchPlaceholder, notFoundContent, filterOption, renderList, render, footer, onHandleSelectAll, onHandleSelect, onFilterChange, onMoveToLeft. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 207.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 33.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: titleText, showSelectAll, filter. Add a type to each one. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `transfer-list.component.ts:258`: Expected expression to be used

### Impact

```mermaid
flowchart LR
  p0["nz-embed-empty"] --> c["NzTransferList"]
  p1["nz-input-wrapper"] --> c
  c --> u0["NzTransfer"]
```

**Components built on NzTransferList**

- [NzTransfer](ng-zorro-antd-nztransfer.md)

## Similarity

```mermaid
quadrantChart
    title NzTransferList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTransferList: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTransfer: [0.58, 0.55]
    NzTimePicker: [0.50, 0.49]
    InputForm: [0.49, 0.72]
    Input: [0.49, 0.74]
    SparkStepperInput: [0.49, 0.53]
    Editable: [0.49, 0.54]
    Input.TextArea: [0.49, 0.55]
    TextArea: [0.49, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTransfer](ng-zorro-antd-nztransfer.md) | ng-zorro-antd | Angular | 74.2 | Both have a list item that can be pressed and show content, and have a text field that can show a hint and be disabled. | Only NzTransfer has a button that can be disabled, and has text in a button. Not found in NzTransfer: what it is for. |
| [NzTimePicker](ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both are text fields. Both have a list item that can be pressed, and have a text field that can show a hint, be disabled and change a value. | Only this one has an image that can show an image or media and carry a label, and has an icon that can draw a picture. Only NzTimePicker has a text field that can suggest entries, respond to keys and react to focus. |
| [InputForm](../rhodist-pilot-spark-android/spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one has a list item that can show content, has a text field that can show a hint, and has a button that can take focus. Only InputForm has text in a text field and a text field. |
| [Input](../rhodist-pilot-spark-android/spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one has a list item that can show content, has a text field that can show a hint, and has a button that can take focus. Only Input has text in a text field and a text field. |
| [SparkStepperInput](../rhodist-pilot-spark-android/spark-sparkstepperinput.md) | spark | Jetpack Compose | 73.0 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one has a list item that can show content, has a text field that can show a hint, and has a button that can take focus. Only SparkStepperInput has text in a text field and a text field. |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 73.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have a button that can take focus. | Only this one has a list item that can be pressed, has a text field that can show a hint, and has an image that can show an image or media. Only Editable has a text field that can show content, and has a button that can carry a label. |
| [Input.TextArea](../rhodist-pilot-ant-design/antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have a button that can take focus. | Only this one has a list item that can be pressed, has a text field that can show a hint, and has an image that can show an image or media. Only Input.TextArea has a text field that can show content, and has a button that can carry a label. |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have a button that can take focus. | Only this one has a list item that can be pressed, has a text field that can show a hint, and has an image that can show an image or media. Only TextArea has a text field that can show content, and has a button that can carry a label. |
