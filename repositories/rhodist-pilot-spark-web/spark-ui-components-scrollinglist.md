---
name: ScrollingList
repository: rhodist-pilot/spark-web
source: packages/components/src/scrolling-list/ScrollingList.tsx
framework: React
written or installed: written
owner: none
score: 84.36
findings:
  - edge case coverage
  - element access
  - example validity
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - small files
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ScrollingList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollingList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ScrollingList"]{1.0000, 0.8393, 0.9028, 0.7000, 0.1667, 0.8347, 0.8819, 1.0000, 0.7778, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 595 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: scrollBehavior, children, className. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Valid examples.** Some code examples contain errors, so copying them won't work. Fix the syntax errors. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ScrollingListContext"] --> c["ScrollingList"]
```

## Similarity

```mermaid
quadrantChart
    title ScrollingList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollingList: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusGuard: [0.34, 0.36]
    Form.Item: [0.31, 0.11]
    ItemHolder: [0.31, 0.10]
    SliderThumb: [0.30, 0.20]
    FormItemLabel: [0.28, 0.31]
    ComboboxInternalDismissButton: [0.27, 0.46]
    SliderImpl: [0.27, 0.23]
    VerticalSlider: [0.27, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) | @base-ui/react | React | 76.0 | Both can show content, and have text that can take focus. | Only this one has room for content. Only FocusGuard has text that can be hidden and show content. Not found in this one: what it is for. |
| [Form.Item](../rhodist-pilot-ant-design/antd-form-item.md) | antd | React | 60.9 | Both can show content, have text that can take focus, and have room for content. | Only Form.Item can appear only sometimes, and has text that can carry a label and show content. Not found in either: what it is for. |
| [ItemHolder](../rhodist-pilot-ant-design/antd-itemholder.md) | antd | React | 60.5 | Both can show content, have text that can take focus, and have room for content. | Only ItemHolder can appear only sometimes, and has text that can carry a label and show content. Not found in either: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can show content, have text that can take focus, and have room for content. | Only SliderThumb can appear only sometimes, and has text that can respond to keys and show content. Not found in either: what it is for. |
| [FormItemLabel](../rhodist-pilot-ant-design/antd-formitemlabel.md) | antd | React | 73.0 | Both can show content, and have text that can take focus. | Only this one has room for content. Only FormItemLabel can appear only sometimes, and has text that can carry a label and show content. Not found in either: what it is for. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both can show content, and have text that can take focus. | Only this one has room for content. Only ComboboxInternalDismissButton has text that can carry a label, be pressed and show content. Not found in this one: what it is for. |
| [SliderImpl](../compose-material3/material3-sliderimpl.md) | material3 | Jetpack Compose | 68.0 | Both can take focus and show content. | Not found in either: what it is for. |
| [VerticalSlider](../compose-material3/material3-verticalslider.md) | material3 | Jetpack Compose | 80.2 | Both can take focus and show content. | Not found in either: what it is for. |
