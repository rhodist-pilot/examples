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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDisabled, nzDataSource, nzTitles, nzOperations, nzListStyle, nzShowSelectAll, nzItemUnit, nzItemsUnit, nzCanMove, nzRenderList, nzRender, nzFooter, nzShowSearch, nzFilterOption, nzSearchPlaceholder, nzNotFoundContent, nzTargetKeys, nzSelectedKeys, nzStatus, nzOneWay, onNzChange, onNzSearchChange, onNzSelectChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 226662 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 35658 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzDisabled, nzShowSelectAll, nzShowSearch. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 9 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 377 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
