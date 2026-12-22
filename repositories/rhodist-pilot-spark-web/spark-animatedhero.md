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
rhodist version: source-28849daf2d67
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

- **Translatable text.** Wrap the 8 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 239.8 KB of code from outside its repository, most of it from gsap, @gsap/react. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title AnimatedHero
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AnimatedHero: [0.93, 0.50] radius: 8, color: #1a7f37
    FormField.CharactersCount: [0.29, 0.89]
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
| [FormField.CharactersCount](spark-ui-components-formfield-characterscount.md) | @spark-ui/components | React | 80.7 | Both are text. Both have text. | Only FormField.CharactersCount has text that can announce changes, be hidden and show content. |
| [NzHighlight](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) | ng-zorro-antd | Angular | 62.9 | Both are text. Both have text. | Only NzHighlight has text that can show content. |
| [PriceTag · @acme/storefront](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both have text. | Only PriceTag · @acme/storefront can appear only sometimes, and has text that can show content. |
| [PriceTag · @fixture/installed-storefront](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both are text. Both have text. | Only PriceTag · @fixture/installed-storefront can appear only sometimes, and has text that can carry a label and show content. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both are text. Both have text. | Only ScrollNumber can appear only sometimes, and has text that can carry a label and show content. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both have text. | Only SingleNumber can appear only sometimes, and has text that can show content. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both have text. | Only SlotMachineNumber can appear only sometimes, and has text that can show content. |
| [StatisticNumber](../rhodist-pilot-ant-design/antd-statisticnumber.md) | antd | React | 75.6 | Both are text. Both have text. | Only StatisticNumber can appear only sometimes, and has text that can show content. |
