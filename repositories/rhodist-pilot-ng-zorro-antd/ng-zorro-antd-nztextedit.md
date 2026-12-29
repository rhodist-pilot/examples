---
name: NzTextEdit
repository: rhodist-pilot/ng-zorro-antd
source: components/typography/text-edit.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 69.66
findings:
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - form field name
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzTextEdit

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTextEdit
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTextEdit"]{0.5294, 1.0000, 0.8889, 0.0000, 0.7692, 0.5952, 0.9167, 1.0000, 0.3000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: text, icon, tooltip, onStartEditing, onEndEditing. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 217.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 33.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 23.0 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 12 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzTextEdit"] --> u0["NzTypography"]
```

**Components built on NzTextEdit**

- [NzTypography](ng-zorro-antd-nztypography.md)

## Similarity

```mermaid
quadrantChart
    title NzTextEdit
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTextEdit: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTypography: [0.55, 0.55]
    Searchbar: [0.44, 0.45]
    ChipSuggestion: [0.43, 0.14]
    Home: [0.39, 0.10]
    PasswordToggleFieldInput: [0.36, 0.59]
    TextFieldView: [0.36, 0.52]
    TextFieldViewInternal: [0.36, 0.61]
    TextField: [0.36, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTypography](ng-zorro-antd-nztypography.md) | ng-zorro-antd | Angular | 72.6 | Both can appear only sometimes, have a text field that can react to focus, and have a button that can be pressed. | Only NzTypography can show content, and has text and room for content. Not found in NzTypography: what it is for. |
| [Searchbar](ng-zorro-antd-searchbar.md) | ng-zorro-antd | Angular | 66.9 | Both are text fields. Both have a text field that can react to focus. | Only this one can appear only sometimes, and has a button that can be pressed. Only Searchbar has a text field that can show a hint. |
| [ChipSuggestion](../rhodist-pilot-spark-android/spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both are text fields. Both have a text field that can react to focus, and have a button that can be pressed. | Only this one can appear only sometimes. Only ChipSuggestion has a text field that can change a value and hold a value, and has an image that can show an image or media. |
| [Home](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | playground-react | React | 45.5 | Both are text fields. Both can react to focus and appear only sometimes, have a button that can be pressed, and have a text field. | Only this one has a text field that can react to focus. Only Home can appear elsewhere on the page, has a button that can react to focus, and has text that can be hidden. |
| [PasswordToggleFieldInput](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldinput.md) | @radix-ui/react-password-toggle-field | React | 74.9 | Both are text fields. Both have a text field that can react to focus. | Only this one can appear only sometimes, and has a button that can be pressed. Only PasswordToggleFieldInput has a text field that can suggest entries, change a value and hold a value. |
| [TextFieldView](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldview.md) | SparkComponentTextInput | SwiftUI | 70.8 | Both are text fields. Both can react to focus and appear only sometimes, have a button that can be pressed, and have a text field. | Only TextFieldView has a text field that can show content and change a value, and has a button that can carry a label. |
| [TextFieldViewInternal](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldviewinternal.md) | SparkComponentTextInput | SwiftUI | 76.5 | Both are text fields. Both can react to focus and appear only sometimes, have a button that can be pressed, and have a text field. | Only TextFieldViewInternal has a text field that can show content and change a value, and has a button that can carry a label. |
| [TextField](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 79.4 | Both are text fields. Both have a text field that can react to focus. | Only this one can appear only sometimes, and has a button that can be pressed. Only TextField has a text field that can ask for a kind of keyboard, change a value and hold a value. |
