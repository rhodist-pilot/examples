---
name: TextareaGroup.TrailingIcon
repository: rhodist-pilot/spark-web
source: packages/components/src/textarea/TextareaTrailingIcon.tsx
framework: React
written or installed: written
owner: none
score: 77.58
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - small dependency tree
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TextareaGroup.TrailingIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextareaGroup.TrailingIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["TextareaGroup.TrailingIcon"]{1.0000, 0.5000, 0.7500, 0.7400, 0.1667, 1.0000, 0.8819, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 33404 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5122 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["InputGroup.TrailingIcon"] --> c["TextareaGroup.TrailingIcon"]
  c --> u0["A11yTextarea"]
```

**Components built on TextareaGroup.TrailingIcon**

- [A11yTextarea](spark-a11ytextarea.md)

## Similarity

```mermaid
quadrantChart
    title TextareaGroup.TrailingIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextareaGroup.TrailingIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxInput: [0.56, 0.46]
    Combobox.LeadingIcon: [0.56, 0.56]
    Dropdown.LeadingIcon: [0.56, 0.55]
    FormItem: [0.56, 0.23]
    FormItemCol: [0.56, 0.40]
    FormItemGridItem: [0.56, 0.40]
    FormItemRow: [0.56, 0.40]
    Icon: [0.56, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxInput](spark-ui-components-checkboxinput.md) | @spark-ui/components | React | 75.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md) | @spark-ui/components | React | 81.0 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md) | @spark-ui/components | React | 80.4 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItem](../rhodist-pilot-naive-ui/naive-ui-formitem.md) | naive-ui | Vue | 61.3 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemCol](../rhodist-pilot-naive-ui/naive-ui-formitemcol.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemGridItem](../rhodist-pilot-naive-ui/naive-ui-formitemgriditem.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemRow](../rhodist-pilot-naive-ui/naive-ui-formitemrow.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Icon](spark-ui-components-icon.md) | @spark-ui/components | React | 79.7 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
