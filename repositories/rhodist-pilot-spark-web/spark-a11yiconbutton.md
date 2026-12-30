---
name: A11yIconButton
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/IconButton.tsx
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
very similar components:
  - A11yButton
  - A11yPopover
  - OneSlidePerMove
  - TwoSlidesPerPage
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# A11yIconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yIconButton"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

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
  p0["Icon"] --> c["A11yIconButton"]
  p1["IconButton"] --> c
  p2["LikeOutline"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yIconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yButton: [0.81, 0.45]
    OneSlidePerMove: [0.77, 0.53]
    TwoSlidesPerPage: [0.77, 0.53]
    A11yPopover: [0.76, 0.45]
    A11yBadge: [0.71, 0.45]
    A11yCollapsible: [0.68, 0.45]
    A11yPagination: [0.64, 0.50]
    Button: [0.60, 0.88]
```

The most similar is A11yButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yButton](spark-a11ybutton.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a region and text in a region. Only A11yButton has an icon in a button and text in a button. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only OneSlidePerMove has a button that can carry a label. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only TwoSlidesPerPage has a button that can carry a label. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon that can draw a picture. Only A11yPopover can carry a label, and has room for content in a region. |
| [A11yBadge](spark-a11ybadge.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon that can show content, and has an icon in a region and text in a region. Only A11yBadge has a status that can carry a label, and has a status in a region. |
| [A11yCollapsible](spark-a11ycollapsible.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only A11yCollapsible has a button that can control another part and open and close. |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a region, a button in a region and text in a region. Only A11yPagination has a link that can go somewhere, and has a list item in a region and a link in a button. |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | This one is a region and Button is a button. Only this one has an icon in a region, a button in a region and text in a region. |
