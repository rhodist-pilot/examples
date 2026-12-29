---
name: TwoSlidesPerPage
repository: rhodist-pilot/spark-web
source: e2e/components/carousel/index.tsx
framework: React
written or installed: written
owner: none
score: 64.04
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - pluralization
  - small dependency tree
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - A11yIconButton
  - A11yPopover
  - OneSlidePerMove
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TwoSlidesPerPage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TwoSlidesPerPage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TwoSlidesPerPage"]{1.0000, 1.0000, 0.5000, 0.1000, 0.7692, 0.4286, 0.9167, 0.6486, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 5 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 96.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 14.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 8.5 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Carousel"] --> c["TwoSlidesPerPage"]
  p1["Carousel.Controls"] --> c
  p2["Carousel.NextButton"] --> c
  p3["Carousel.PageIndicator"] --> c
  p4["Carousel.PagePicker"] --> c
  p5["Carousel.PrevButton"] --> c
  p6["Carousel.Slide"] --> c
  p7["Carousel.Slides"] --> c
  p8["Carousel.Viewport"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TwoSlidesPerPage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TwoSlidesPerPage: [0.93, 0.50] radius: 8, color: #1a7f37
    OneSlidePerMove: [0.87, 0.50]
    A11yPopover: [0.82, 0.43]
    A11yIconButton: [0.77, 0.47]
    A11yButton: [0.71, 0.43]
    A11yBadge: [0.68, 0.43]
    A11yCollapsible: [0.66, 0.43]
    A11yPagination: [0.60, 0.47]
    A11yAvatar: [0.59, 0.38]
```

The most similar is OneSlidePerMove. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a region that can show content, and have a button that can announce changes, show that it is busy and carry a label. | — |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a region that can show content, and have a button that can announce changes, show that it is busy and be disabled. | Only this one has an icon that can draw a picture. Only A11yPopover has room for content in a region. |
| [A11yIconButton](spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a button that can carry a label. |
| [A11yButton](spark-a11ybutton.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a region that can show content, has a button that can carry a label, and has an icon in a region. Only A11yButton has an icon in a button and text in a button. |
| [A11yBadge](spark-a11ybadge.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a region that can show content, has a button that can carry a label, and has an icon in a region. Only A11yBadge has a status that can carry a label, and has a status in a region. |
| [A11yCollapsible](spark-a11ycollapsible.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a button that can carry a label. Only A11yCollapsible has a button that can control another part and open and close. |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a button that can carry a label, and has an icon in a region and a button in a region. Only A11yPagination has a link that can go somewhere, and has a list item in a region and a link in a button. |
| [A11yAvatar](spark-a11yavatar.md) | spark | React | 56.8 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only A11yAvatar has a status that can carry a label, and has an image that can be hidden and load something. |
