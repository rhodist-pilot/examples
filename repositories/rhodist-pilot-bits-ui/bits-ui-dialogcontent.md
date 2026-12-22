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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, children, child, ref. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 63469 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 110.8 KB of code from outside its repository, most of it from runed, tabbable, svelte-toolbelt. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
