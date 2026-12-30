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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, size, intent, isBackgroundVisible, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    AvatarFallback: [0.45, 0.46]
    BackgroundColorPreview: [0.45, 0.08]
    BitsConfigDirectionTest: [0.45, 0.43]
    Cell · rc-component/table: [0.45, 0.39]
    Cell · antd: [0.45, 0.50]
    CheckboxIndicator: [0.45, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11ySpinner](spark-a11yspinner.md) | spark | React | 57.5 | Both can appear only sometimes, have text that can show content, and have text in a status and a status. | This one is a status and A11ySpinner is a region. Only A11ySpinner has a status in a region. |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Only this one has a status and text in a status. Only AccordionDemo has text. Not found in AccordionDemo: what it is for. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both can appear only sometimes, and have text that can show content. | This one is a status and AvatarFallback is text. Only this one has text in a status. |
| [BackgroundColorPreview](spark-backgroundcolorpreview.md) | spark | React | 49.4 | Both can appear only sometimes, and have text that can show content. | Only this one has a status and text in a status. Only BackgroundColorPreview has text. Not found in BackgroundColorPreview: what it is for. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, and have text that can show content. | This one is a status and BitsConfigDirectionTest is text. Only this one has text in a status. |
| [Cell · @rc-component/table](../react-component-table/rc-component-table-cell.md) | @rc-component/table | React | 68.0 | Both can appear only sometimes, and have text that can show content. | Only this one has a status and text in a status. Only Cell · @rc-component/table has text. Not found in Cell · @rc-component/table: what it is for. |
| [Cell · antd](../rhodist-pilot-ant-design/antd-cell.md) | antd | React | 74.8 | Both can appear only sometimes, and have text that can show content. | Only this one has a status and text in a status. Only Cell · antd has text. Not found in Cell · antd: what it is for. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 84.9 | Both can appear only sometimes, and have text that can show content. | This one is a status and CheckboxIndicator is text. Only this one has text in a status. |
