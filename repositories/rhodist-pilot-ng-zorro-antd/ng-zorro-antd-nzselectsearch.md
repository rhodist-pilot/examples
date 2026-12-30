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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzId, disabled, mirrorSync, showInput, focusTrigger, value, autofocus, onValueChange, onIsComposingChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: disabled, mirrorSync, showInput, focusTrigger, value, autofocus. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
