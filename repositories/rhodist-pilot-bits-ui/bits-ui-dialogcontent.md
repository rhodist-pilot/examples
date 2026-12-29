---
name: DialogContent
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/dialog/components/dialog-content.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 68.53
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DialogContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DialogContent"]{0.6667, 1.0000, 0.7095, 0.2899, 0.0000, 0.7857, 0.9167, 1.0000, 0.7059, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, children, child, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 63.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 110.8 KB of code from outside its repository, mostly from runed, tabbable, svelte-toolbelt. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["DismissibleLayer"] --> c["DialogContent"]
  p1["EscapeLayer"] --> c
  p2["FocusScope"] --> c
  p3["ScrollLock"] --> c
  p4["TextSelectionLayer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DialogContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogContent: [0.93, 0.50] radius: 8, color: #1a7f37
    CdkDialogContainer: [0.25, 0.54]
    Dialog: [0.22, 0.57]
    A11yCheckbox: [0.19, 0.27]
    SlideOver: [0.19, 0.36]
    CopyBtn: [0.18, 0.49]
    Form.Item: [0.18, 0.37]
    ItemHolder: [0.18, 0.37]
    TabsContent: [0.17, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CdkDialogContainer](../angular-components/angular-cdk-cdkdialogcontainer.md) | @angular/cdk | Angular | 70.8 | Both can hold focus until dismissed, carry a description, take focus and carry a label. | Only this one can appear only sometimes. Only CdkDialogContainer can appear elsewhere on the page. Not found in either: what it is for. |
| [Dialog](../rhodist-pilot-headlessui/headlessui-vue-dialog.md) | @headlessui/vue | Vue | 72.9 | Both can hold focus until dismissed, carry a description, carry a label and show content. | Only this one can take focus and appear only sometimes. Only Dialog can appear elsewhere on the page. Not found in either: what it is for. |
| [A11yCheckbox](../rhodist-pilot-spark-web/spark-a11ycheckbox.md) | spark | React | 54.6 | Both can carry a description, carry a label, appear only sometimes and show content. | Only this one can hold focus until dismissed and take focus, and has room for content. Only A11yCheckbox has a group in a region, text in a group and text in a region. Not found in this one: what it is for. |
| [SlideOver](../rhodist-pilot-headlessui/playground-vue-slideover.md) | playground-vue | Vue | 59.9 | Both can hold focus until dismissed, carry a description, carry a label and show content. | Only this one can take focus and appear only sometimes. Only SlideOver can appear elsewhere on the page, has a button that can be pressed, and has text in a button. Not found in either: what it is for. |
| [CopyBtn](../rhodist-pilot-ant-design/antd-copybtn.md) | antd | React | 68.1 | Both can take focus, carry a label and appear only sometimes, and have room for content. | Only this one can hold focus until dismissed and carry a description. Only CopyBtn has a button that can be pressed. Not found in this one: what it is for. |
| [Form.Item](../rhodist-pilot-ant-design/antd-form-item.md) | antd | React | 60.9 | Both can take focus, carry a label and appear only sometimes, and have room for content. | Only this one can hold focus until dismissed and carry a description. Not found in either: what it is for. |
| [ItemHolder](../rhodist-pilot-ant-design/antd-itemholder.md) | antd | React | 60.5 | Both can take focus, carry a label and appear only sometimes, and have room for content. | Only this one can hold focus until dismissed and carry a description. Not found in either: what it is for. |
| [TabsContent](bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both can take focus, carry a label and appear only sometimes, and have room for content. | Only this one can hold focus until dismissed and carry a description. Only TabsContent has a tab panel that can be hidden. Not found in this one: what it is for. |
