---
name: A11yAvatar
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Avatar.tsx
framework: React
written or installed: written
owner: none
score: 56.83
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
  - validated urls
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# A11yAvatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yAvatar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["A11yAvatar"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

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

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Avatar"] --> c["A11yAvatar"]
  p1["Avatar.Action"] --> c
  p2["Avatar.Image"] --> c
  p3["Avatar.OnlineBadge"] --> c
  p4["Avatar.Placeholder"] --> c
  p5["Avatar.User"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yAvatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yBadge: [0.65, 0.55]
    A11yPopover: [0.63, 0.55]
    OneSlidePerMove: [0.59, 0.62]
    TwoSlidesPerPage: [0.59, 0.62]
    A11yIconButton: [0.57, 0.59]
    A11yLinkBox: [0.56, 0.55]
    A11yDrawer: [0.54, 0.55]
    A11yAlertDialog: [0.54, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yBadge](spark-a11ybadge.md) | spark | React | 59.7 | Both are regions. Both have a status that can carry a label and show content, and have a button that can announce changes and show that it is busy. | Only this one has an image that can be hidden, load something and show an image or media. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an image that can be hidden, load something and show an image or media. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a status that can carry a label, and has an image that can be hidden and load something. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a status that can carry a label, and has an image that can be hidden and load something. |
| [A11yIconButton](spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a status that can carry a label, and has an image that can be hidden and load something. |
| [A11yLinkBox](spark-a11ylinkbox.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy and be disabled, and have an image that can show an image or media. | Only this one has a status that can carry a label, and has an image that can be hidden and load something. Only A11yLinkBox has a link that can go somewhere, and has an icon in an article and a link in a heading. |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an image that can load something and show an image or media, and has an icon that can draw a picture. Only A11yDrawer can carry a description, and has text that can control another part and take focus. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an image that can load something and show an image or media, and has an icon that can draw a picture. Only A11yAlertDialog can carry a description, and has text that can control another part and take focus. |
