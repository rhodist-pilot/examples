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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text, icon, tooltip, onStartEditing, onEndEditing. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 217462 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 33193 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 23.0 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 12 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
