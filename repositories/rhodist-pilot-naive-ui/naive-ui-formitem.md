---
name: FormItem
repository: rhodist-pilot/naive-ui
source: src/form/src/FormItem.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 61.3
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# FormItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FormItem"]{1.0000, 0.5507, 0.2143, 0.0000, 0.5000, 0.6472, 1.0000, 0.5109, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: label, labelWidth, labelStyle, labelAlign, labelPlacement, path, first, rulePath, required, showRequireMark, requireMarkPlacement, showFeedback, rule, size, ignorePathChange, validationStatus, feedback, feedbackClass, feedbackStyle, showLabel, labelProps, contentClass, contentStyle. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 46.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 148.5 KB of code from outside its repository, mostly from lodash-es, async-validator, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 8.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: labelWidth, labelStyle, labelAlign, labelPlacement, showRequireMark, requireMarkPlacement, showFeedback, rule, size, validationStatus, feedbackStyle, showLabel, labelProps, contentStyle. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 44 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 670 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["FormItem"] --> u0["FormItemCol"]
  c --> u1["FormItemGridItem"]
```

**Components built on FormItem**

- [FormItemCol](naive-ui-formitemcol.md)
- [FormItemGridItem](naive-ui-formitemgriditem.md)

## Similarity

```mermaid
quadrantChart
    title FormItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormItem: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxInput: [0.56, 0.80]
    Combobox.LeadingIcon: [0.56, 0.83]
    Dropdown.LeadingIcon: [0.56, 0.82]
    FormItemCol: [0.56, 0.67]
    FormItemGridItem: [0.56, 0.67]
    FormItemRow: [0.56, 0.67]
    Icon: [0.56, 0.81]
    InputGroup.LeadingIcon: [0.56, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxInput](../rhodist-pilot-spark-web/spark-ui-components-checkboxinput.md) | @spark-ui/components | React | 79.2 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Combobox.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-combobox-leadingicon.md) | @spark-ui/components | React | 81.0 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Dropdown.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-dropdown-leadingicon.md) | @spark-ui/components | React | 80.4 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemCol](naive-ui-formitemcol.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemGridItem](naive-ui-formitemgriditem.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemRow](naive-ui-formitemrow.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Icon](../rhodist-pilot-spark-web/spark-ui-components-icon.md) | @spark-ui/components | React | 79.7 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [InputGroup.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-leadingicon.md) | @spark-ui/components | React | 76.9 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
