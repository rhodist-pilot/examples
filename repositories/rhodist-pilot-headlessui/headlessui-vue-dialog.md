---
name: Dialog
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/dialog/dialog.ts
framework: Vue
written or installed: written
owner: none
score: 72.92
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - input documentation
  - semantic elements
  - simple functions
  - small files
  - state coverage
  - style overrides
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Dialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Dialog"]{0.5000, 1.0000, 0.8125, 0.0714, 0.8000, 1.0000, 0.7192, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, static, unmount, open, initialFocus, id, role, onClose. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 47 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 411 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: initialFocus, role. Add a type to each one. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 65.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FocusTrap"] --> c["Dialog · @headlessui/vue"]
  p1["ForcePortalRoot"] --> c
  p2["Portal"] --> c
  p3["PortalGroup"] --> c
  c --> u0["Dialog · playground-vue"]
  c --> u1["SlideOver"]
  c --> u2["TabsInDialog"]
```

**Components built on Dialog**

- [Dialog · playground-vue](playground-vue-dialog.md)
- [SlideOver](playground-vue-slideover.md)
- [TabsInDialog](playground-vue-tabsindialog.md)

## Similarity

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog: [0.93, 0.50] radius: 8, color: #1a7f37
    CdkDialogContainer: [0.29, 0.47]
    SlideOver: [0.27, 0.28]
    DialogContent: [0.22, 0.43]
    CheckboxGroup: [0.18, 0.67]
    A11yCheckbox: [0.17, 0.19]
    NavigationMenu: [0.15, 0.59]
    SelectGroup: [0.15, 0.47]
    WaCheckboxGroup: [0.14, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CdkDialogContainer](../angular-components/angular-cdk-cdkdialogcontainer.md) | @angular/cdk | Angular | 70.8 | Both can hold focus until dismissed, carry a description, appear elsewhere on the page and carry a label. | Only CdkDialogContainer can take focus. Not found in either: what it is for. |
| [SlideOver](playground-vue-slideover.md) | playground-vue | Vue | 59.9 | Both can hold focus until dismissed, carry a description, appear elsewhere on the page and carry a label. | Only SlideOver has a button that can be pressed, and has text in a button. Not found in either: what it is for. |
| [DialogContent](../rhodist-pilot-bits-ui/bits-ui-dialogcontent.md) | bits-ui | Svelte | 68.5 | Both can hold focus until dismissed, carry a description, carry a label and show content. | Only this one can appear elsewhere on the page. Only DialogContent can take focus and appear only sometimes. Not found in either: what it is for. |
| [CheckboxGroup](../rhodist-pilot-spark-web/spark-ui-components-checkboxgroup.md) | @spark-ui/components | React | 83.2 | Both can carry a description, carry a label and show content. | Only this one can hold focus until dismissed and appear elsewhere on the page. Only CheckboxGroup has room for content in a group. Not found in this one: what it is for. |
| [A11yCheckbox](../rhodist-pilot-spark-web/spark-a11ycheckbox.md) | spark | React | 54.6 | Both can carry a description, carry a label and show content. | Only this one can hold focus until dismissed and appear elsewhere on the page. Only A11yCheckbox has a group in a region, text in a group and text in a region. Not found in this one: what it is for. |
| [NavigationMenu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 78.2 | Both can appear elsewhere on the page, carry a label and show content. | Only this one can hold focus until dismissed and carry a description. Not found in this one: what it is for. |
| [SelectGroup](../rhodist-pilot-primitives/radix-ui-react-select-selectgroup.md) | @radix-ui/react-select | React | 71.1 | Both can appear elsewhere on the page, carry a label and show content. | Only this one can hold focus until dismissed and carry a description. Not found in this one: what it is for. |
| [WaCheckboxGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-wacheckboxgroup.md) | @awesome.me/webawesome | Lit | 78.5 | Both can carry a description, carry a label and show content. | Only this one can hold focus until dismissed and appear elsewhere on the page. Only WaCheckboxGroup has text that can be hidden, and has text in a group. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
