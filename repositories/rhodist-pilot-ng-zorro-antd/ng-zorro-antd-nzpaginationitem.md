---
name: NzPaginationItem
repository: rhodist-pilot/ng-zorro-antd
source: components/pagination/pagination-item.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 77.78
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - state coverage
  - translatable text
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

# NzPaginationItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzPaginationItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzPaginationItem"]{1.0000, 1.0000, 0.8889, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.5000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: active, locale, index, disabled, direction, type, itemRender, onDiffIndex, onGotoIndex. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 36.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: active, disabled, direction. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzPaginationItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzPaginationItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ListItem: [0.54, 0.57]
    ProgressTracker.Step: [0.45, 0.60]
    DateRangePopup: [0.43, 0.44]
    Combobox.Item: [0.40, 0.53]
    Dropdown.Item: [0.38, 0.52]
    MenuItem: [0.35, 0.50]
    Menu.Item: [0.35, 0.45]
    Toast: [0.34, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ListItem](../rhodist-pilot-ant-design/antd-components-transfer-listitem-listitem.md) | antd | React | 81.8 | Both are list items. Both can be pressed, have a list item that can carry a label, and have a button that can carry a label and be disabled. | Only this one has a list item that can be pressed. Only ListItem has text that can react to hover and be pressed, and has a button that can be pressed. |
| [ProgressTracker.Step](../rhodist-pilot-spark-web/spark-ui-components-progresstracker-step.md) | @spark-ui/components | React | 83.7 | Both are list items. Both can be pressed, have a button that can carry a label and be disabled, and have a button in a list item. | Only this one has a list item that can carry a label, be pressed and show content. Only ProgressTracker.Step has a list item that can mark the current item, has a button that can be pressed, and has room for content in a button. |
| [DateRangePopup](ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both are list items. Both have a list item that can be pressed, have a button that can carry a label and be disabled, and have a button in a list item. | Only this one has a list item that can carry a label. Only DateRangePopup has a list item that can react to hover, has a list that can show content, and has a button that can show content. |
| [Combobox.Item](../rhodist-pilot-spark-web/spark-ui-components-combobox-item.md) | @spark-ui/components | React | 79.6 | Both are list items. Both can appear only sometimes, and have a list item that can carry a label and show content. | Only this one has a list item that can be pressed, and has a button that can carry a label and be disabled. Only Combobox.Item has a list item that can be selected, and has room for content in a list item. |
| [Dropdown.Item](../rhodist-pilot-spark-web/spark-ui-components-dropdown-item.md) | @spark-ui/components | React | 79.1 | Both are list items. Both have a list item that can carry a label and show content. | Only this one has a list item that can be pressed, and has a button that can carry a label and be disabled. Only Dropdown.Item has a list item that can be selected, and has room for content in a list item. |
| [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) | @rc-component/menu | React | 78.0 | Both are list items. Both can be disabled, and have a list item that can be pressed and show content. | Only this one has a list item that can carry a label, and has a button that can carry a label and be disabled. Only MenuItem has a list item that can react to focus, respond to keys and take focus. |
| [Menu.Item](../rhodist-pilot-ant-design/antd-menu-item.md) | antd | React | 74.8 | Both are list items. Both can be disabled, and have a list item that can be pressed and show content. | Only this one has a list item that can carry a label, and has a button that can carry a label and be disabled. Only Menu.Item has a list item that can react to focus, respond to keys and take focus. |
| [Toast](../wobsoriano-svelte-sonner/svelte-sonner-toast.md) | svelte-sonner | Svelte | 69.7 | Both are list items. Both have a list item that can be pressed, have a button that can carry a label, and have a button in a list item. | Only this one has a list item that can carry a label and show content, and has a button that can be disabled. Only Toast has a list item that can announce changes, take drag and drop and take focus. |
