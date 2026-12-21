---
name: ComboboxPopup
repository: mui/base-ui
source: combobox/popup/ComboboxPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 69.21
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - semantic elements
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ComboboxPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxPopup"]{0.0000, 1.0000, 0.8000, 0.5714, 0.8572, 0.8417, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ComboboxPopup.mjs:31`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxPopup.mjs:32`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxPopup.mjs:33`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 84489 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10256 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ComboboxInternalDismissButton"] --> c["ComboboxPopup"]
  p1["FloatingFocusManager"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ComboboxPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxInternalDismissButton: [0.53, 0.71]
    Form.Item: [0.39, 0.36]
    FormItemLabel: [0.39, 0.51]
    ItemHolder: [0.39, 0.35]
    RovingFocusGroupItem: [0.38, 0.44]
    ToolbarButton: [0.35, 0.60]
    NzSelectItem: [0.30, 0.47]
    Circle: [0.30, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxInternalDismissButton](base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both have text that can take focus, carry a label, be pressed and show content. | Only this one can react to focus and appear only sometimes. Not found in this one: what it is for. |
| [Form.Item](../rhodist-pilot-ant-design/antd-form-item.md) | antd | React | 60.9 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one can react to focus, and has text that can be pressed. Only Form.Item has room for content in text. Not found in either: what it is for. |
| [FormItemLabel](../rhodist-pilot-ant-design/antd-formitemlabel.md) | antd | React | 69.6 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one can react to focus, and has text that can be pressed. Only FormItemLabel has room for content in text. Not found in either: what it is for. |
| [ItemHolder](../rhodist-pilot-ant-design/antd-itemholder.md) | antd | React | 60.5 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one can react to focus, and has text that can be pressed. Only ItemHolder has room for content in text. Not found in either: what it is for. |
| [RovingFocusGroupItem](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can react to focus, and have text that can take focus, be pressed and show content. | Only this one has text that can carry a label. Only RovingFocusGroupItem has text that can respond to keys, and has room for content in text. Not found in either: what it is for. |
| [ToolbarButton](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 75.5 | Both can react to focus, and have text that can take focus, be pressed and show content. | Only this one has text that can carry a label. Only ToolbarButton has text that can respond to keys, has a button that can be pressed, and has a button in text. Not found in this one: what it is for. |
| [NzSelectItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzselectitem.md) | ng-zorro-antd | Angular | 67.6 | Both can carry a label and appear only sometimes, and have text that can be pressed and show content. | Only this one can react to focus, and has text that can take focus. Not found in either: what it is for. |
| [Circle](../rhodist-pilot-naive-ui/naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both can appear only sometimes, and have text that can carry a label, be pressed and show content. | Only this one can react to focus, and has text that can take focus. Only Circle has text that can be disabled and be hidden, and has an icon that can draw a picture. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
