---
name: A11yButton
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Button.tsx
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
  - A11yIconButton
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# A11yButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yButton"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
  p0["Button"] --> c["A11yButton"]
  p1["FavoriteOutline"] --> c
  p2["Icon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yButton: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yIconButton: [0.81, 0.55]
    A11yPopover: [0.73, 0.50]
    OneSlidePerMove: [0.71, 0.57]
    TwoSlidesPerPage: [0.71, 0.57]
    A11yBadge: [0.69, 0.50]
    Tabs.List: [0.68, 0.93]
    A11yCollapsible: [0.65, 0.50]
    Button: [0.65, 0.93]
```

The most similar is A11yIconButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yIconButton](spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only A11yIconButton has an icon in a region and text in a region. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon that can draw a picture, and has an icon in a button. Only A11yPopover can carry a label, has a region that can show content, and has room for content in a region. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only OneSlidePerMove has a region that can show content, has a button that can carry a label, and has an icon in a region. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only TwoSlidesPerPage has a region that can show content, has a button that can carry a label, and has an icon in a region. |
| [A11yBadge](spark-a11ybadge.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon that can show content, and has an icon in a button and text in a button. Only A11yBadge has a status that can carry a label and show content, and has a status in a region. |
| [Tabs.List](spark-ui-components-tabs-list.md) | @spark-ui/components | React | 85.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a button in a region, a region and room for content in a button. Only Tabs.List has a button. Not found in Tabs.List: what it is for. |
| [A11yCollapsible](spark-a11ycollapsible.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only A11yCollapsible has a button that can control another part and open and close, and has an icon in a region. |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | This one is a region and Button is a button. Only this one has an icon in a button, a button in a region and text in a button. |
