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
rhodist version: source-42e1f44fabbe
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

- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
- **Dependency weight.** The component delivers 8.5 KB of code from outside its repository, most of it from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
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
