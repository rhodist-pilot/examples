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
rhodist version: source-28849daf2d67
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

- **Translatable text.** Wrap the 5 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
- **Dependency weight.** The component delivers 211.5 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
