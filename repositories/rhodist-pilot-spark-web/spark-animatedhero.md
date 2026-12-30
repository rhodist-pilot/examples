---
name: AnimatedHero
repository: rhodist-pilot/spark-web
source: documentation/components/AnimatedHero.tsx
framework: React
written or installed: written
owner: none
score: 57.31
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - license compatibility
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# AnimatedHero

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AnimatedHero
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["AnimatedHero"]{1.0000, 0.8000, 0.0714, 0.0000, 0.4286, 1.0000, 0.6486, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 8 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 239.8 KB of code from outside its repository, mostly from gsap, @gsap/react. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title AnimatedHero
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AnimatedHero: [0.93, 0.50] radius: 8, color: #1a7f37
    FormField.CharactersCount: [0.29, 0.91]
    NzHighlight: [0.29, 0.59]
    PriceTag · acme/storefront: [0.29, 0.39]
    PriceTag · fixture/installed-storefront: [0.29, 0.75]
    ScrollNumber: [0.29, 0.80]
    SingleNumber: [0.29, 0.81]
    SlotMachineNumber: [0.29, 0.67]
    StatisticNumber: [0.29, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FormField.CharactersCount](spark-ui-components-formfield-characterscount.md) | @spark-ui/components | React | 82.1 | Both are text. Both have text. | Only FormField.CharactersCount has text that can announce changes, be hidden and show content. |
| [NzHighlight](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) | ng-zorro-antd | Angular | 62.9 | Both are text. Both have text. | Only NzHighlight has text that can show content. |
| [PriceTag · @acme/storefront](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both have text. | Only PriceTag · @acme/storefront can appear only sometimes, and has text that can show content. |
| [PriceTag · @fixture/installed-storefront](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both are text. Both have text. | Only PriceTag · @fixture/installed-storefront can appear only sometimes, and has text that can carry a label and show content. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both are text. Both have text. | Only ScrollNumber can appear only sometimes, and has text that can carry a label and show content. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both have text. | Only SingleNumber can appear only sometimes, and has text that can show content. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both have text. | Only SlotMachineNumber can appear only sometimes, and has text that can show content. |
| [StatisticNumber](../rhodist-pilot-ant-design/antd-statisticnumber.md) | antd | React | 75.6 | Both are text. Both have text. | Only StatisticNumber can appear only sometimes, and has text that can show content. |
