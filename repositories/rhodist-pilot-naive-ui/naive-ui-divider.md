---
name: Divider
repository: rhodist-pilot/naive-ui
source: src/divider/src/Divider.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 71.18
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - semantic elements
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Divider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Divider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Divider"]{0.6667, 1.0000, 0.8889, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: titlePlacement, dashed, vertical. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 18159 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: titlePlacement. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Divider.tsx:5`: Identifier 'Fragment' is imported but never used.

### Impact

```mermaid
flowchart LR
  c["Divider"] --> u0["ThemeEditor"]
```

**Components built on Divider**

- [ThemeEditor](naive-ui-themeeditor.md)

## Similarity

```mermaid
quadrantChart
    title Divider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Divider · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    HorizontalDivider: [0.50, 0.63]
    VerticalDivider: [0.50, 0.55]
    MenuSeparator: [0.37, 0.33]
    Divider · antd: [0.35, 0.66]
    DateEntryContainer: [0.35, 0.60]
    DatePicker: [0.35, 0.60]
    DateRangePicker: [0.35, 0.62]
    AccordionMountAnimationTest: [0.32, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HorizontalDivider](../rhodist-pilot-spark-android/spark-horizontaldivider.md) | spark | Jetpack Compose | 78.9 | Both are separators. Both can appear only sometimes and show content, and have a separator. | Only this one has room for content in a separator. Only HorizontalDivider has room for content. |
| [VerticalDivider](../rhodist-pilot-spark-android/spark-verticaldivider.md) | spark | Jetpack Compose | 74.3 | Both are separators. Both can appear only sometimes and show content, and have a separator. | Only this one has room for content in a separator. Only VerticalDivider has room for content. |
| [MenuSeparator](../rhodist-pilot-bits-ui/bits-ui-menuseparator.md) | bits-ui | Svelte | 60.9 | Both are separators. Both can appear only sometimes and show content, and have room for content in a separator and a separator. | Only MenuSeparator has a separator that can show content, and has room for content. |
| [Divider · antd](../rhodist-pilot-ant-design/antd-divider.md) | antd | React | 81.0 | Both are separators. Both can appear only sometimes and show content, and have a separator. | Only this one has room for content in a separator. Only Divider · antd has text that can show content, and has text in a separator and room for content in text. |
| [DateEntryContainer](../compose-material3/material3-dateentrycontainer.md) | material3 | Jetpack Compose | 77.4 | Both can appear only sometimes and show content, and have a separator. | Only this one has room for content in a separator. Only DateEntryContainer has room for content. Not found in DateEntryContainer: what it is for. |
| [DatePicker](../compose-material3/material3-datepicker.md) | material3 | Jetpack Compose | 76.9 | Both can appear only sometimes and show content, and have a separator. | Only this one has room for content in a separator. Only DatePicker has room for content. Not found in DatePicker: what it is for. |
| [DateRangePicker](../compose-material3/material3-daterangepicker.md) | material3 | Jetpack Compose | 78.2 | Both can appear only sometimes and show content, and have a separator. | Only this one has room for content in a separator. Only DateRangePicker has room for content. Not found in DateRangePicker: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in AccordionMountAnimationTest: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
