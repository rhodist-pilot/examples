---
name: PriceTag
repository: rhodist-pilot/acme-storefront
source: src/components/PriceTag.vue
framework: Vue
written or installed: written
owner: none
score: 50.83
findings:
  - accessibility tests
  - changelog
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - input defaults
  - input documentation
  - locale aware formatting
  - null tolerance
  - spacing tokens
  - state coverage
  - text overflow handling
  - theme compatibility
  - typography tokens
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PriceTag

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PriceTag
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PriceTag"]{0.1029, 0.8000, 0.0000, 0.4000, 1.0000, 1.0000, 1.0000, 0.5000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: amount, compareAt. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 7 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["PriceTag"] --> u0["ProductCard"]
```

**Components built on PriceTag**

- [ProductCard](acme-storefront-productcard.md)

## Similarity

```mermaid
quadrantChart
    title PriceTag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PriceTag: [0.93, 0.50] radius: 8, color: #1a7f37
    SingleNumber: [0.72, 0.92]
    SlotMachineNumber: [0.72, 0.77]
    StatisticNumber: [0.72, 0.91]
    Checkbox: [0.69, 0.97]
    Code: [0.69, 0.79]
    Dropdown.Value: [0.69, 0.97]
    TableHeaderSelectionCheckbox: [0.69, 0.73]
    TableSelectionCheckbox: [0.69, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [StatisticNumber](../rhodist-pilot-ant-design/antd-statisticnumber.md) | antd | React | 75.6 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Checkbox has room for content in text. |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Code has room for content in text. |
| [Dropdown.Value](../rhodist-pilot-spark-web/spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Dropdown.Value has room for content in text. |
| [TableHeaderSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) | @spark-ui/components | React | 64.4 | Both are text. Both can appear only sometimes, and have text that can show content. | Only TableHeaderSelectionCheckbox has room for content in text. |
| [TableSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableselectioncheckbox.md) | @spark-ui/components | React | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only TableSelectionCheckbox has room for content in text. |
