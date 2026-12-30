---
name: A11yProgressTracker
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/ProgressTracker.tsx
framework: React
written or installed: written
owner: none
score: 59.71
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
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# A11yProgressTracker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yProgressTracker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yProgressTracker"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 9 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 8.5 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ProgressTracker"] --> c["A11yProgressTracker"]
  p1["ProgressTracker.Step"] --> c
  p2["ProgressTracker.StepIndicator"] --> c
  p3["ProgressTracker.StepLabel"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yProgressTracker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yProgressTracker: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTracker.Step: [0.44, 0.90]
    A11yDropdown: [0.43, 0.50]
    OneSlidePerMove: [0.39, 0.57]
    TwoSlidesPerPage: [0.39, 0.57]
    A11yBreadcrumb: [0.39, 0.50]
    A11yPagination: [0.38, 0.55]
    A11yChip: [0.38, 0.39]
    A11yPopover: [0.37, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressTracker.Step](spark-ui-components-progresstracker-step.md) | @spark-ui/components | React | 83.7 | Both have a list item that can mark the current item, and have a button that can carry a label, be disabled and be pressed. | This one is a region and ProgressTracker.Step is a list item. Only this one has a list that can show content, and has text that can be hidden and show content. Only ProgressTracker.Step has room for content in a button. |
| [A11yDropdown](spark-a11ydropdown.md) | spark | React | 59.7 | Both are regions. Both have a list that can show content, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has text that can be hidden, and has a list in a navigation. Only A11yDropdown has a list item that can be selected, carry a label and show content. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has text that can be hidden, and has a navigation in a region. Only OneSlidePerMove has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has text that can be hidden, and has a navigation in a region. Only TwoSlidesPerPage has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [A11yBreadcrumb](spark-a11ybreadcrumb.md) | spark | React | 59.7 | Both are regions. Both can mark the current item and be disabled, have a list that can show content, and have text that can show content. | Only this one has a list item that can mark the current item, has a button that can carry a label, and has text that can be hidden. Only A11yBreadcrumb has a link that can mark the current item and be disabled, and has a navigation that can carry a label. |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both are regions. Both have a list that can show content, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has a button that can carry a label, and has text that can be hidden. Only A11yPagination has a button that can announce changes and show that it is busy, and has a link that can show content. |
| [A11yChip](spark-a11ychip.md) | spark | React | 52.9 | Both are regions. Both can be pressed, have a button that can carry a label and be disabled, and have text that can show content. | Only this one has a list item that can mark the current item, has a list that can show content, and has text that can be hidden. Only A11yChip has a button that can take focus and show content, and has text that can be pressed. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both can be hidden, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has text that can be hidden, and has a list in a navigation. Only A11yPopover has a region that can show content, and has a button that can announce changes and show that it is busy. |
