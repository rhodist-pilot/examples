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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bezier, color, width, height, animationDuration, pauseDuration. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 115484 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20634 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 140.5 KB of code from outside its repository, most of it from d3-selection, d3-transition, d3-brush. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `EaseCurvePreview.tsx:37`: React Hook useEffect has missing dependencies: 'margin.bottom', 'margin.left', 'margin.top', and 'margin.right'
  - `EaseCurvePreview.tsx:125`: Unexpected erasing operation. This expression will always evaluate to zero.
  - `EaseCurvePreview.tsx:228`: Unexpected erasing operation. This expression will always evaluate to zero.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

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
