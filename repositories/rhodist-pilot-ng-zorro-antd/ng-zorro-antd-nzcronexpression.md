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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzStatus, nzSize, nzType, nzCollapseDisable, nzExtra, nzSemantic, nzBorderless, nzDisabled. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 551229 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 60868 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 364.9 KB of code from outside its repository, most of it from luxon, cron-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: nzBorderless, nzDisabled. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
