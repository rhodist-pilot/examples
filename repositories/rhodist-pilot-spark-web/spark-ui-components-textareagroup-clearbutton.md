---
name: TextareaGroup.ClearButton
repository: rhodist-pilot/spark-web
source: packages/components/src/textarea/TextareaClearButton.tsx
framework: React
written or installed: written
owner: none
score: 74.66
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components:
  - Combobox.ClearButton
  - InputGroup.ClearButton
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TextareaGroup.ClearButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextareaGroup.ClearButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TextareaGroup.ClearButton"]{1.0000, 0.8333, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 33410 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5127 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, ref. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["InputGroup.ClearButton"] --> c["TextareaGroup.ClearButton"]
```

## Similarity

```mermaid
quadrantChart
    title TextareaGroup.ClearButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextareaGroup.ClearButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.ClearButton: [0.86, 0.61]
    InputGroup.ClearButton: [0.86, 0.63]
    NzAlert: [0.61, 0.63]
    CopyBtn: [0.59, 0.39]
    ComboboxClear: [0.57, 0.75]
    NzButton: [0.52, 0.57]
    Dropdown.Trigger: [0.52, 0.60]
    ButtonNestedSlottable: [0.51, 0.16]
```

The most similar is Combobox.ClearButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both are buttons. Both have a button that can take focus and be pressed, have text that can show content, and have an icon in a button. | — |
| [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both are buttons. Both have a button that can take focus and be pressed, have text that can show content, and have an icon in a button. | — |
| [NzAlert](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has an icon that can show content and draw a picture, and has an icon in a button. Only NzAlert has text. Not found in NzAlert: what it is for. |
| [CopyBtn](../rhodist-pilot-ant-design/antd-copybtn.md) | antd | React | 68.1 | Both are buttons. Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has an icon that can show content, and has an icon in a button and text in a button. Only CopyBtn has a button that can carry a label, and has room for content in text and text. |
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 89.5 | Both are buttons. Both can appear only sometimes, and have a button that can take focus and be pressed. | Only this one has text that can show content, and has an icon in a button and text in a button. Only ComboboxClear has a button that can show content. |
| [NzButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both are buttons. Both can appear only sometimes, have a button that can take focus and be pressed, and have text in a button. | Only this one has text that can show content, has an icon that can show content, and has an icon in a button. Only NzButton has a button that can be disabled and show content, and has room for content in a button. |
| [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both can appear only sometimes, have a button that can be pressed, have text that can show content, and have an icon in a button. | Only this one has a button that can take focus. Only Dropdown.Trigger has a button that can be disabled, and has room for content in text and text. |
| [ButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both are buttons. Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one can appear only sometimes, has a button that can take focus, and has an icon in a button. |
