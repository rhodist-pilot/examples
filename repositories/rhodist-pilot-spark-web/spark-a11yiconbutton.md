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
rhodist version: source-28849daf2d67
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

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
