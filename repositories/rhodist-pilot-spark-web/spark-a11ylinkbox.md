---
name: A11yLinkBox
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/LinkBox.tsx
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

# A11yLinkBox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yLinkBox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yLinkBox"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `LinkBox.tsx:14`: Redundant `alt` attribute.

### Impact

```mermaid
flowchart LR
  p0["FavoriteOutline"] --> c["A11yLinkBox"]
  p1["Icon"] --> c
  p2["IconButton"] --> c
  p3["LinkBox"] --> c
  p4["LinkBox.Link"] --> c
  p5["LinkBox.Raised"] --> c
  p6["TextLink"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yLinkBox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yLinkBox: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yPagination: [0.65, 0.55]
    A11yPopover: [0.61, 0.50]
    OneSlidePerMove: [0.58, 0.57]
    TwoSlidesPerPage: [0.58, 0.57]
    A11yIconButton: [0.57, 0.55]
    A11yButton: [0.56, 0.50]
    A11yAvatar: [0.56, 0.45]
    A11yBadge: [0.54, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has an image that can show an image or media and carry a label, and has an article in a region. Only A11yPagination has a list item in a region, a link in a button and an icon in a list item. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, has an image that can show an image or media, and has an icon in an article. Only A11yPopover has a button in a region and room for content in a region. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, and has an image that can show an image or media and carry a label. Only OneSlidePerMove has a button that can carry a label, and has an icon in a region and a button in a region. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, and has an image that can show an image or media and carry a label. Only TwoSlidesPerPage has a button that can carry a label, and has an icon in a region and a button in a region. |
| [A11yIconButton](spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, and has an image that can show an image or media and carry a label. Only A11yIconButton has an icon in a region, a button in a region and text in a region. |
| [A11yButton](spark-a11ybutton.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can show content and go somewhere, and has an image that can show an image or media. Only A11yButton has an icon in a button, a button in a region and text in a button. |
| [A11yAvatar](spark-a11yavatar.md) | spark | React | 56.8 | Both are regions. Both have a button that can announce changes, show that it is busy and be disabled, and have an image that can show an image or media. | Only this one has a link that can go somewhere, and has an icon in an article and a link in a heading. Only A11yAvatar has a status that can carry a label, and has an image that can be hidden and load something. |
| [A11yBadge](spark-a11ybadge.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can show content and go somewhere, and has an image that can show an image or media. Only A11yBadge has a status that can carry a label, and has a status in a region and a button in a region. |
