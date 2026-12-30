---
name: NzRateItem
repository: rhodist-pilot/ng-zorro-antd
source: components/rate/rate-item.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 68.98
findings:
  - accessibility tests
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
rhodist version: source-253f0ffe9790
---

# NzRateItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzRateItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzRateItem"]{0.3333, 1.0000, 0.9333, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: character, index, allowHalf, onItemHover, onItemClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 32.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: index. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzRateItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzRateItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuTrigger: [0.27, 0.62]
    App: [0.24, 0.26]
    Checkbox: [0.24, 0.68]
    Group: [0.24, 0.60]
    Transfer.List: [0.24, 0.61]
    ScrollBar: [0.22, 0.49]
    Mermaid: [0.21, 0.57]
    Popup: [0.21, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can react to hover, be pressed and show content. | Only ContextMenuTrigger can appear only sometimes. Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover, be pressed and show content. | Only App can appear only sometimes. Not found in either: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can react to hover, be pressed and show content. | Only Checkbox can appear only sometimes, and has room for content in text. Not found in either: what it is for. |
| [Group](../rhodist-pilot-ant-design/antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can react to hover, be pressed and show content. | Only Group can appear only sometimes, and has room for content in text. Not found in either: what it is for. |
| [Transfer.List](../rhodist-pilot-ant-design/antd-transfer-list.md) | antd | React | 75.5 | Both can react to hover, be pressed and show content. | Only Transfer.List can appear only sometimes, and has room for content in text. Not found in either: what it is for. |
| [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) | @rc-component/virtual-list | React | 68.7 | Both can react to hover and be pressed. | Only this one can show content. Not found in either: what it is for. |
| [Mermaid](../ant-design-x/ant-design-x-mermaid.md) | @ant-design/x | React | 73.3 | Both can react to hover, be pressed and show content. | Only Mermaid can appear only sometimes. Not found in either: what it is for. |
| [Popup](../react-component-trigger/rc-component-trigger-popup.md) | @rc-component/trigger | React | 63.1 | Both can react to hover, be pressed and show content. | Only Popup can appear only sometimes. Not found in either: what it is for. |
