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
rhodist version: source-104857db1256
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

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
