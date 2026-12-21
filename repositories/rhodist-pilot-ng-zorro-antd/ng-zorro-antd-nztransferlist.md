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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: direction, titleText, showSelectAll, dataSource, itemUnit, itemsUnit, filter, oneWay, disabled, showSearch, searchPlaceholder, notFoundContent, filterOption, renderList, render, footer, onHandleSelectAll, onHandleSelect, onFilterChange, onMoveToLeft. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 207407 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 33347 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: titleText, showSelectAll, filter. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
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
