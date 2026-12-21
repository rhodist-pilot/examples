---
name: Combobox.SelectedItems
repository: rhodist-pilot/spark-web
source: packages/components/src/combobox/ComboboxSelectedItems.tsx
framework: React
written or installed: written
owner: none
score: 75.52
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - pluralization
  - small dependency tree
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Combobox.SelectedItems

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Combobox.SelectedItems
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Combobox.SelectedItems"]{1.0000, 1.0000, 0.5000, 0.7500, 0.8000, 0.1667, 0.9167, 0.8819, 0.8000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 55369 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["DeleteOutline"] --> c["Combobox.SelectedItems"]
  p1["Icon"] --> c
  p2["SelectedItem"] --> c
  c --> u0["A11yCombobox"]
```

**Components built on Combobox.SelectedItems**

- [A11yCombobox](spark-a11ycombobox.md)

## Similarity

```mermaid
quadrantChart
    title Combobox.SelectedItems
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Combobox.SelectedItems: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterDropdownClear: [0.50, 0.55]
    MenuClear: [0.50, 0.69]
    NzAlert: [0.40, 0.61]
    Combobox.ClearButton: [0.40, 0.60]
    InputGroup.ClearButton: [0.40, 0.61]
    TextareaGroup.ClearButton: [0.40, 0.49]
    NzPageHeader: [0.36, 0.40]
    NzInputWrapper: [0.34, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilterDropdownClear](../mui-base-ui/base-ui-react-filterdropdownclear.md) | @base-ui/react | React | 78.2 | Both can show content, and have a button that can be hidden, take focus and be pressed. | Only this one can appear only sometimes, has text that can show content, and has an icon that can show content. Only FilterDropdownClear has a button that can show content. Not found in this one: what it is for. Not found in FilterDropdownClear: what it is for and what it is made of. |
| [MenuClear](../mui-base-ui/base-ui-react-menuclear.md) | @base-ui/react | React | 87.1 | Both can show content, and have a button that can be hidden, take focus and be pressed. | Only this one can appear only sometimes, has text that can show content, and has an icon that can show content. Only MenuClear has a button that can show content. Not found in this one: what it is for. Not found in MenuClear: what it is for and what it is made of. |
| [NzAlert](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has an icon that can show content and draw a picture. Only NzAlert has text in a button and a button. Not found in either: what it is for. |
| [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has text. Only Combobox.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
| [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has text. Only InputGroup.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
| [TextareaGroup.ClearButton](spark-ui-components-textareagroup-clearbutton.md) | @spark-ui/components | React | 74.7 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has text. Only TextareaGroup.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can be hidden, and has an icon that can show content and draw a picture. Only NzPageHeader has a button and room for content. Not found in either: what it is for. |
| [NzInputWrapper](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has an icon that can show content and draw a picture. Only NzInputWrapper has a button that can show content, and has a button in text and room for content in a button. Not found in either: what it is for. |
