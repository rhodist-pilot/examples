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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, label, deletable, removeIcon, contentTemplateOutletContext, contentTemplateOutlet, onDelete. _Effort: small._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 38569 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: disabled, displayLabelInHtml, deletable. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
