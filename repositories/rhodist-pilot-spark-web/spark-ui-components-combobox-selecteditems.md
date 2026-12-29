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
rhodist version: source-104857db1256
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

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 55.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    FilterDropdownClear: [0.50, 0.57]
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
| [FilterDropdownClear](../mui-base-ui/base-ui-react-filterdropdownclear.md) | @base-ui/react | React | 79.8 | Both can show content, and have a button that can be hidden, take focus and be pressed. | Only this one can appear only sometimes, has text that can show content, and has an icon that can show content. Only FilterDropdownClear has a button that can show content. Not found in this one: what it is for. Not found in FilterDropdownClear: what it is for and what it is made of. |
| [MenuClear](../mui-base-ui/base-ui-react-menuclear.md) | @base-ui/react | React | 87.1 | Both can show content, and have a button that can be hidden, take focus and be pressed. | Only this one can appear only sometimes, has text that can show content, and has an icon that can show content. Only MenuClear has a button that can show content. Not found in this one: what it is for. Not found in MenuClear: what it is for and what it is made of. |
| [NzAlert](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has an icon that can show content and draw a picture. Only NzAlert has text in a button and a button. Not found in either: what it is for. |
| [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has text. Only Combobox.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
| [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has text. Only InputGroup.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
| [TextareaGroup.ClearButton](spark-ui-components-textareagroup-clearbutton.md) | @spark-ui/components | React | 74.7 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has text. Only TextareaGroup.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can be hidden, and has an icon that can show content and draw a picture. Only NzPageHeader has a button and room for content. Not found in either: what it is for. |
| [NzInputWrapper](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can be hidden, and has an icon that can show content and draw a picture. Only NzInputWrapper has a button that can show content, and has a button in text and room for content in a button. Not found in either: what it is for. |
