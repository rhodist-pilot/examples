---
name: Dropdown.LeadingIcon
repository: rhodist-pilot/spark-web
source: packages/components/src/dropdown/DropdownLeadingIcon.tsx
framework: React
written or installed: written
owner: none
score: 80.37
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - small dependency tree
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Dropdown.LeadingIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown.LeadingIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Dropdown.LeadingIcon"]{1.0000, 0.8000, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["Dropdown.LeadingIcon"]
  c --> u0["A11yDropdown"]
  c --> u1["DropdownWithAdjacentButtons"]
```

**Components built on Dropdown.LeadingIcon**

- [A11yDropdown](spark-a11ydropdown.md)
- [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md)

## Similarity

```mermaid
quadrantChart
    title Dropdown.LeadingIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown.LeadingIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxInput: [0.56, 0.42]
    Combobox.LeadingIcon: [0.56, 0.51]
    FormItem: [0.56, 0.18]
    FormItemCol: [0.56, 0.35]
    FormItemGridItem: [0.56, 0.35]
    FormItemRow: [0.56, 0.35]
    Icon: [0.56, 0.49]
    InputGroup.LeadingIcon: [0.56, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxInput](spark-ui-components-checkboxinput.md) | @spark-ui/components | React | 75.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md) | @spark-ui/components | React | 81.0 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItem](../rhodist-pilot-naive-ui/naive-ui-formitem.md) | naive-ui | Vue | 61.3 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemCol](../rhodist-pilot-naive-ui/naive-ui-formitemcol.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemGridItem](../rhodist-pilot-naive-ui/naive-ui-formitemgriditem.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemRow](../rhodist-pilot-naive-ui/naive-ui-formitemrow.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Icon](spark-ui-components-icon.md) | @spark-ui/components | React | 79.7 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md) | @spark-ui/components | React | 76.9 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
