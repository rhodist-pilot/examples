---
name: A11yPopover
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Popover.tsx
framework: React
written or installed: written
owner: none
score: 59.66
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
very similar components:
  - A11yBadge
  - A11yIconButton
  - OneSlidePerMove
  - TwoSlidesPerPage
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# A11yPopover

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yPopover
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yPopover"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 5 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
- **Dependency weight.** The component brings in 211.5 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, tslib. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["A11yPopover"]
  p1["Popover"] --> c
  p2["Popover.Arrow"] --> c
  p3["Popover.CloseButton"] --> c
  p4["Popover.Content"] --> c
  p5["Popover.Header"] --> c
  p6["Popover.Portal"] --> c
  p7["Popover.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yPopover
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yPopover: [0.93, 0.50] radius: 8, color: #1a7f37
    OneSlidePerMove: [0.82, 0.57]
    TwoSlidesPerPage: [0.82, 0.57]
    A11yBadge: [0.78, 0.50]
    A11yIconButton: [0.76, 0.55]
    A11yButton: [0.73, 0.50]
    A11yCollapsible: [0.64, 0.50]
    A11yAvatar: [0.63, 0.45]
    A11yPagination: [0.63, 0.55]
```

The most similar is OneSlidePerMove. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a region that can show content, and have a button that can announce changes, show that it is busy and be disabled. | Only this one has room for content in a region. Only OneSlidePerMove has an icon that can draw a picture. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a region that can show content, and have a button that can announce changes, show that it is busy and be disabled. | Only this one has room for content in a region. Only TwoSlidesPerPage has an icon that can draw a picture. |
| [A11yBadge](spark-a11ybadge.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a region that can show content, and has room for content in a region. |
| [A11yIconButton](spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one can carry a label, and has room for content in a region. Only A11yIconButton has an icon that can draw a picture. |
| [A11yButton](spark-a11ybutton.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one can carry a label, has a region that can show content, and has room for content in a region. Only A11yButton has an icon that can draw a picture, and has an icon in a button. |
| [A11yCollapsible](spark-a11ycollapsible.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one can carry a label, and has room for content in a region. Only A11yCollapsible has a button that can control another part and open and close, and has an icon that can draw a picture. |
| [A11yAvatar](spark-a11yavatar.md) | spark | React | 56.8 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only A11yAvatar has an image that can be hidden, load something and show an image or media. |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one can carry a label, and has a button in a region and room for content in a region. Only A11yPagination has a link that can go somewhere, and has a link in a button and an icon in a list item. |
