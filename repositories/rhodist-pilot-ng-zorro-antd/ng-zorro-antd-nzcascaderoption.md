---
name: NzCascaderOption
repository: rhodist-pilot/ng-zorro-antd
source: components/cascader/cascader-option.component.ts
framework: Angular
written or installed: written
owner: "@laffery"
score: 72.25
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - keyboard operability
  - semantic elements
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

# NzCascaderOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCascaderOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCascaderOption"]{0.3333, 1.0000, 0.9333, 0.0000, 0.8308, 0.5952, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: optionTemplate, node, activated, highlightText, nzLabelProperty, columnIndex, expandIcon, dir, checkable, onCheck. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 41.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: activated, nzLabelProperty. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzCascaderOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCascaderOption: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelectItem: [0.42, 0.42]
    FieldLabel: [0.30, 0.66]
    FormLabel: [0.30, 0.50]
    Label: [0.30, 0.58]
    Radio: [0.30, 0.64]
    RadioButton: [0.30, 0.57]
    ResizeButton: [0.30, 0.41]
    ComboboxInternalDismissButton: [0.28, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSelectItem](ng-zorro-antd-nzselectitem.md) | ng-zorro-antd | Angular | 67.6 | Both can carry a label and appear only sometimes, and have text that can be pressed. | Not found in either: what it is for. |
| [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md) | @base-ui/react | React | 81.8 | Both can show content, and have text that can be pressed. | Only this one can carry a label and appear only sometimes. Not found in this one: what it is for. |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both can show content, and have text that can be pressed. | Only this one can carry a label and appear only sometimes. Not found in this one: what it is for. |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 76.9 | Both can show content, and have text that can be pressed. | Only this one can carry a label and appear only sometimes. Not found in this one: what it is for. |
| [Radio](../rhodist-pilot-ant-design/antd-radio.md) | antd | React | 80.8 | Both can carry a label and appear only sometimes, and have text that can be pressed. | Only Radio has text that can react to hover, and has room for content in text. Not found in either: what it is for. |
| [RadioButton](../rhodist-pilot-ant-design/antd-radiobutton.md) | antd | React | 76.6 | Both can carry a label and appear only sometimes, and have text that can be pressed. | Only RadioButton has text that can react to hover, and has room for content in text. Not found in either: what it is for. |
| [ResizeButton](../rhodist-pilot-naive-ui/naive-ui-resizebutton.md) | naive-ui | Vue | 66.9 | Both have text that can be pressed. | Only this one can carry a label and appear only sometimes. Not found in this one: what it is for. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both can carry a label and show content, and have text that can be pressed. | Only this one can appear only sometimes. Only ComboboxInternalDismissButton has text that can take focus. Not found in this one: what it is for. |
