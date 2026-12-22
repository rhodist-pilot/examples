---
name: NzSelectSearch
repository: rhodist-pilot/ng-zorro-antd
source: components/select/select-search.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 68.29
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - form field name
  - import hygiene
  - input documentation
  - interaction tests
  - labels from page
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

# NzSelectSearch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSelectSearch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSelectSearch"]{0.5625, 1.0000, 0.7381, 0.0000, 0.3692, 0.5952, 0.9167, 1.0000, 1.0000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, disabled, mirrorSync, showInput, focusTrigger, value, autofocus, onValueChange, onIsComposingChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: disabled, mirrorSync, showInput, focusTrigger, value, autofocus. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzSelectSearch"] --> u0["NzCascader"]
  c --> u1["NzSelectTopControl"]
  c --> u2["NzTreeSelect"]
```

**Components built on NzSelectSearch**

- [NzCascader](ng-zorro-antd-nzcascader.md)
- [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md)
- [NzTreeSelect](ng-zorro-antd-nztreeselect.md)

## Similarity

```mermaid
quadrantChart
    title NzSelectSearch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSelectSearch: [0.93, 0.50] radius: 8, color: #1a7f37
    Component: [0.54, 0.49]
    TableColumnResizer: [0.54, 0.45]
    PasswordToggleFieldInput: [0.53, 0.61]
    ResizableTextArea: [0.51, 0.63]
    ColorPreview: [0.50, 0.45]
    ShakeErrorExample: [0.50, 0.23]
    FieldControl: [0.49, 0.76]
    Input: [0.49, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Component](../ankurk91-vue-flatpickr-component/vue-flatpickr-component-component.md) | vue-flatpickr-component | Vue | 67.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one can appear only sometimes, and has a text field that can suggest entries and take focus when shown. |
| [TableColumnResizer](../rhodist-pilot-spark-web/spark-ui-components-tablecolumnresizer.md) | @spark-ui/components | React | 65.6 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one can appear only sometimes, and has a text field that can suggest entries and take focus when shown. |
| [PasswordToggleFieldInput](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldinput.md) | @radix-ui/react-password-toggle-field | React | 74.9 | Both are text fields. Both have a text field that can suggest entries, change a value and hold a value. | Only this one can appear only sometimes, and has a text field that can take focus when shown and be disabled. Only PasswordToggleFieldInput has a text field that can react to focus. |
| [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) | @rc-component/input | React | 75.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one can appear only sometimes, and has a text field that can suggest entries and take focus when shown. Only ResizableTextArea has a text field that can show content. |
| [ColorPreview](../rhodist-pilot-naive-ui/naive-ui-colorpreview.md) | naive-ui | Vue | 65.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has a text field that can suggest entries, take focus when shown and be disabled. |
| [ShakeErrorExample](../rhodist-pilot-spark-android/spark-catalog-shakeerrorexample.md) | spark-catalog | Jetpack Compose | 52.3 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has a text field that can suggest entries, take focus when shown and be disabled. |
| [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field that can take focus when shown, be disabled, change a value and hold a value. | Only this one can appear only sometimes, has a text field that can suggest entries, and has text. Only FieldControl has a text field that can carry a label, work in a form and respond to keys. |
| [Input](../mui-base-ui/base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field that can take focus when shown, be disabled, change a value and hold a value. | Only this one can appear only sometimes, has a text field that can suggest entries, and has text. Only Input has a text field that can carry a label, work in a form and respond to keys. |
