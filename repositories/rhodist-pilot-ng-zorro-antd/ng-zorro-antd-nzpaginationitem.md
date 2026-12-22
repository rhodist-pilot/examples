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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: active, locale, index, disabled, direction, type, itemRender, onDiffIndex, onGotoIndex. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 36036 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: active, disabled, direction. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
