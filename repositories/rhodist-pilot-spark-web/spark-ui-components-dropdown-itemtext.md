---
name: Dropdown.ItemText
repository: rhodist-pilot/spark-web
source: packages/components/src/dropdown/DropdownItemText.tsx
framework: React
written or installed: written
owner: none
score: 76.14
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Dropdown.ItemText

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown.ItemText
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dropdown.ItemText"]{1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 53.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Dropdown.ItemText"] --> u0["DropdownMultipleField"]
```

**Components built on Dropdown.ItemText**

- [DropdownMultipleField](spark-dropdownmultiplefield.md)

## Similarity

```mermaid
quadrantChart
    title Dropdown.ItemText
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown.ItemText: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge · acme/react: [0.68, 0.10]
    Badge · fixture/feature-react-wrapper: [0.68, 0.66]
    Chip.Content: [0.68, 0.52]
    Chip.LeadingIcon: [0.68, 0.49]
    Chip.TrailingIcon: [0.68, 0.49]
    ChipIcon: [0.68, 0.52]
    Combobox.ItemText: [0.68, 0.53]
    IconWrapper: [0.68, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge · @acme/react](../rhodist-pilot-acme-design-system/acme-react-badge.md) | @acme/react | React | 51.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Badge · @fixture/feature-react-wrapper](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badge.md) | @fixture/feature-react-wrapper | React | 85.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.Content](spark-ui-components-chip-content.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [ChipIcon](spark-ui-components-chipicon.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) | @spark-ui/components | React | 78.0 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [IconWrapper](../rhodist-pilot-ant-design/antd-iconwrapper.md) | antd | React | 78.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
