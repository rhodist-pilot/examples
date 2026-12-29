---
name: ComponentDecisionTree
repository: rhodist-pilot/spark-web
source: documentation/helpers/ComponentDecisionTree/index.tsx
framework: React
written or installed: written
owner: none
score: 38.36
findings:
  - border tokens
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few hardcoded values
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - license compatibility
  - null tolerance
  - pluralization
  - simple functions
  - small dependency tree
  - small files
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - typography tokens
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComponentDecisionTree

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComponentDecisionTree
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComponentDecisionTree"]{0.1956, 0.6667, 0.2429, 0.0000, 0.4286, 0.8153, 0.6486, 0.0000, 0.3334, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 3 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: tree, components. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 532.9 KB of code from outside its repository, mostly from @xyflow/react, @xyflow/system, d3-selection. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 305 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Background"] --> c["ComponentDecisionTree"]
  p1["Controls"] --> c
  p2["FlowController"] --> c
  p3["MiniMap"] --> c
  p4["ReactFlow"] --> c
  c --> u0["ComponentDecisionGuide"]
```

**Components built on ComponentDecisionTree**

- [ComponentDecisionGuide](spark-componentdecisionguide.md)

## Similarity

```mermaid
quadrantChart
    title ComponentDecisionTree
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComponentDecisionTree: [0.93, 0.50] radius: 8, color: #1a7f37
    MiniMap: [0.49, 0.91]
    AccountBookFilled: [0.28, 0.97]
    AccountBookOutlined: [0.28, 0.97]
    AccountBookTwoTone: [0.28, 0.97]
    AimOutlined: [0.28, 0.97]
    AlertFilled: [0.28, 0.97]
    AlertOutlined: [0.28, 0.97]
    AlertTwoTone: [0.28, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MiniMap](../xyflow-xyflow/xyflow-react-minimap.md) | @xyflow/react | React | 63.1 | Both can appear elsewhere on the page, and have an image that can be pressed, carry a label and draw a picture. | Only this one has room for content and an icon. Not found in either: what it is for. |
| [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can be pressed and carry a label. | Only this one can appear elsewhere on the page, has an image that can draw a picture, and has room for content. Only AccountBookFilled has an image that can take focus. Not found in this one: what it is for. |
| [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can be pressed and carry a label. | Only this one can appear elsewhere on the page, has an image that can draw a picture, and has room for content. Only AccountBookOutlined has an image that can take focus. Not found in this one: what it is for. |
| [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can be pressed and carry a label. | Only this one can appear elsewhere on the page, has an image that can draw a picture, and has room for content. Only AccountBookTwoTone has an image that can take focus. Not found in this one: what it is for. |
| [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can be pressed and carry a label. | Only this one can appear elsewhere on the page, has an image that can draw a picture, and has room for content. Only AimOutlined has an image that can take focus. Not found in this one: what it is for. |
| [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can be pressed and carry a label. | Only this one can appear elsewhere on the page, has an image that can draw a picture, and has room for content. Only AlertFilled has an image that can take focus. Not found in this one: what it is for. |
| [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can be pressed and carry a label. | Only this one can appear elsewhere on the page, has an image that can draw a picture, and has room for content. Only AlertOutlined has an image that can take focus. Not found in this one: what it is for. |
| [AlertTwoTone](../ant-design-ant-design-icons/ant-design-icons-alerttwotone.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can be pressed and carry a label. | Only this one can appear elsewhere on the page, has an image that can draw a picture, and has room for content. Only AlertTwoTone has an image that can take focus. Not found in this one: what it is for. |
