---
name: Spinner
repository: rhodist-pilot/spark-web
source: packages/components/src/spinner/Spinner.tsx
framework: React
written or installed: written
owner: none
score: 74.73
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Spinner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Spinner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Spinner"]{0.7500, 1.0000, 0.8889, 0.6042, 0.4000, 0.1667, 0.9167, 0.8819, 1.0000, 0.3333, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, size, intent, isBackgroundVisible, ref. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["VisuallyHidden"] --> c["Spinner"]
  c --> u0["A11ySpinner"]
  c --> u1["Button"]
  c --> u2["Combobox.Items"]
```

**Components built on Spinner**

- [A11ySpinner](spark-a11yspinner.md)
- [Button](spark-ui-components-button.md)
- [Combobox.Items](spark-ui-components-combobox-items.md)

## Similarity

```mermaid
quadrantChart
    title Spinner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Spinner: [0.93, 0.50] radius: 8, color: #1a7f37
    A11ySpinner: [0.49, 0.21]
    AccordionDemo: [0.45, 0.16]
    AvatarFallback: [0.45, 0.45]
    BackgroundColorPreview: [0.45, 0.08]
    BitsConfigDirectionTest: [0.45, 0.43]
    Cell · rc-component/table: [0.45, 0.39]
    Cell · antd: [0.45, 0.50]
    CheckboxIndicator: [0.45, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11ySpinner](spark-a11yspinner.md) | spark | React | 57.5 | Both can appear only sometimes, have text that can show content, and have text in a status and a status. | This one is a status and A11ySpinner is a region. Only A11ySpinner has a status in a region. |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Only this one has a status and text in a status. Only AccordionDemo has text. Not found in AccordionDemo: what it is for. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 71.5 | Both can appear only sometimes, and have text that can show content. | This one is a status and AvatarFallback is text. Only this one has text in a status. |
| [BackgroundColorPreview](spark-backgroundcolorpreview.md) | spark | React | 49.4 | Both can appear only sometimes, and have text that can show content. | Only this one has a status and text in a status. Only BackgroundColorPreview has text. Not found in BackgroundColorPreview: what it is for. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, and have text that can show content. | This one is a status and BitsConfigDirectionTest is text. Only this one has text in a status. |
| [Cell · @rc-component/table](../react-component-table/rc-component-table-cell.md) | @rc-component/table | React | 68.0 | Both can appear only sometimes, and have text that can show content. | Only this one has a status and text in a status. Only Cell · @rc-component/table has text. Not found in Cell · @rc-component/table: what it is for. |
| [Cell · antd](../rhodist-pilot-ant-design/antd-cell.md) | antd | React | 74.8 | Both can appear only sometimes, and have text that can show content. | Only this one has a status and text in a status. Only Cell · antd has text. Not found in Cell · antd: what it is for. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 83.8 | Both can appear only sometimes, and have text that can show content. | This one is a status and CheckboxIndicator is text. Only this one has text in a status. |
