---
name: A11ySlider
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Slider.tsx
framework: React
written or installed: written
owner: none
score: 62.52
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# A11ySlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11ySlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["A11ySlider"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 176.8 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Slider"] --> c["A11ySlider"]
  p1["Slider.Control"] --> c
  p2["Slider.Indicator"] --> c
  p3["Slider.Thumb"] --> c
  p4["Slider.Track"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11ySlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11ySlider: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yCheckbox: [0.43, 0.37]
    CheckboxGroup: [0.41, 0.81]
    MenuFilterGroup: [0.41, 0.77]
    MenuGroupPlain: [0.41, 0.67]
    SelectGroup: [0.41, 0.85]
    SliderRoot: [0.41, 0.82]
    Slider: [0.41, 0.84]
    BadgeGroup: [0.41, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yCheckbox](spark-a11ycheckbox.md) | spark | React | 54.6 | Both are regions. Both have a group that can carry a label and show content, and have a region. | Only this one can be pressed, and has a form in a region and a group in a form. Only A11yCheckbox has a group that can carry a description, and has a group in a region and text in a group. |
| [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both have a group that can carry a label and show content. | This one is a region and CheckboxGroup is a group. Only this one can be pressed, and has a form in a region and a group in a form. |
| [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both have a group that can carry a label and show content. | This one is a region and MenuFilterGroup is a group. Only this one can be pressed, and has a form in a region and a group in a form. |
| [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md) | @base-ui/react | React | 72.6 | Both have a group that can carry a label and show content. | This one is a region and MenuGroupPlain is a group. Only this one can be pressed, and has a form in a region and a group in a form. |
| [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) | @base-ui/react | React | 83.8 | Both have a group that can carry a label and show content. | This one is a region and SelectGroup is a group. Only this one can be pressed, and has a form in a region and a group in a form. |
| [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both have a group that can carry a label and show content. | This one is a region and SliderRoot is a group. Only this one can be pressed, and has a form in a region and a group in a form. |
| [Slider](spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both have a group that can carry a label and show content. | This one is a region and Slider is a group. Only this one can be pressed, and has a form in a region and a group in a form. Only Slider has room for content. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both have a group that can carry a label and show content. | This one is a region and BadgeGroup is a group. Only this one can be pressed, and has a form in a region and a group in a form. Only BadgeGroup has room for content in a group. |
