---
name: EaseCurvePreview
repository: rhodist-pilot/spark-web
source: documentation/styling/EaseCurvePreview.tsx
framework: React
written or installed: written
owner: none
score: 60.78
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - license compatibility
  - simple functions
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# EaseCurvePreview

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title EaseCurvePreview
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["EaseCurvePreview"]{1.0000, 0.8000, 0.0714, 0.0000, 0.4286, 0.8875, 0.6486, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: bezier, color, width, height, animationDuration, pauseDuration. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 115.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 140.5 KB of code from outside its repository, mostly from d3-selection, d3-transition, d3-brush. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `EaseCurvePreview.tsx:37`: React Hook useEffect has missing dependencies: 'margin.bottom', 'margin.left', 'margin.top', and 'margin.right'
  - `EaseCurvePreview.tsx:125`: Unexpected erasing operation. This expression will always evaluate to zero.
  - `EaseCurvePreview.tsx:228`: Unexpected erasing operation. This expression will always evaluate to zero.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title EaseCurvePreview
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    EaseCurvePreview: [0.93, 0.50] radius: 8, color: #1a7f37
    Accessibility: [0.05, 0.87]
    Accessibility16Filled: [0.05, 0.83]
    Accessibility16Regular: [0.05, 0.83]
    Accessibility20Filled: [0.05, 0.83]
    Accessibility20Regular: [0.05, 0.83]
    Accessibility24Filled: [0.05, 0.83]
    Accessibility24Regular: [0.05, 0.83]
    Accessibility28Filled: [0.05, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both have an icon. | Only Accessibility has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility16Filled has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility16Regular has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility20Filled has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility20Regular](../microsoft-fluentui-system-icons/ac/es-accessibility20regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility20Regular has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility24Filled](../microsoft-fluentui-system-icons/ac/es-accessibility24filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility24Filled has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility24Regular](../microsoft-fluentui-system-icons/ac/es-accessibility24regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility24Regular has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility28Filled](../microsoft-fluentui-system-icons/ac/es-accessibility28filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility28Filled has an icon that can show content and draw a picture. Not found in this one: what it is for. |
