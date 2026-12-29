---
name: NzSelectItem
repository: rhodist-pilot/ng-zorro-antd
source: components/select/select-item.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 67.6
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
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

# NzSelectItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSelectItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSelectItem"]{0.3333, 1.0000, 0.8750, 0.0357, 0.3692, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled, label, deletable, removeIcon, contentTemplateOutletContext, contentTemplateOutlet, onDelete. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 38.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: disabled, displayLabelInHtml, deletable. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzSelectItem"] --> u0["NzCascader"]
  c --> u1["NzSelectTopControl"]
  c --> u2["NzTreeSelect"]
```

**Components built on NzSelectItem**

- [NzCascader](ng-zorro-antd-nzcascader.md)
- [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md)
- [NzTreeSelect](ng-zorro-antd-nztreeselect.md)

## Similarity

```mermaid
quadrantChart
    title NzSelectItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSelectItem: [0.93, 0.50] radius: 8, color: #1a7f37
    FieldLabel: [0.42, 0.74]
    FormLabel: [0.42, 0.57]
    Label: [0.42, 0.66]
    NzCascaderOption: [0.42, 0.58]
    ComboboxInternalDismissButton: [0.37, 0.74]
    Layout.Sider: [0.35, 0.53]
    DemoCodeContainer: [0.34, 0.41]
    DemoCodeTabs: [0.34, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md) | @base-ui/react | React | 81.8 | Both have text that can be pressed and show content. | Only this one can carry a label and appear only sometimes. Not found in this one: what it is for. |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both have text that can be pressed and show content. | Only this one can carry a label and appear only sometimes. Not found in this one: what it is for. |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 76.9 | Both have text that can be pressed and show content. | Only this one can carry a label and appear only sometimes. Not found in this one: what it is for. |
| [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) | ng-zorro-antd | Angular | 72.3 | Both can carry a label and appear only sometimes, and have text that can be pressed. | Not found in either: what it is for. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both can carry a label, and have text that can be pressed and show content. | Only this one can appear only sometimes. Only ComboboxInternalDismissButton has text that can take focus. Not found in this one: what it is for. |
| [Layout.Sider](../rhodist-pilot-ant-design/antd-layout-sider.md) | antd | React | 69.6 | Both can appear only sometimes, and have text that can be pressed and show content. | Only this one can carry a label. Only Layout.Sider has room for content in a complementary. Not found in this one: what it is for. |
| [DemoCodeContainer](../rhodist-pilot-bits-ui/docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can carry a label, be pressed and appear only sometimes, and have text that can show content. | Only this one has text that can be pressed. Only DemoCodeContainer has a button that can be pressed. Not found in either: what it is for. |
| [DemoCodeTabs](../rhodist-pilot-bits-ui/docs-democodetabs.md) | docs | Svelte | 66.5 | Both can carry a label, be pressed and appear only sometimes, and have text that can show content. | Only this one has text that can be pressed. Only DemoCodeTabs has a button that can be pressed. Not found in either: what it is for. |
