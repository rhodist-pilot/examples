---
name: A11ySpinner
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Spinner.tsx
framework: React
written or installed: written
owner: none
score: 57.52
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
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# A11ySpinner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11ySpinner
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["A11ySpinner"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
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

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Spinner"] --> c["A11ySpinner"]
```

## Similarity

```mermaid
quadrantChart
    title A11ySpinner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11ySpinner: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRatingDisplay: [0.55, 0.58]
    A11yKbd: [0.52, 0.45]
    A11yTag: [0.52, 0.45]
    A11yIcon: [0.51, 0.50]
    A11ySkeleton: [0.50, 0.50]
    Spinner: [0.49, 0.79]
    AccordionDemo: [0.45, 0.44]
    AvatarFallback: [0.45, 0.75]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yRatingDisplay](spark-a11yratingdisplay.md) | spark | React | 62.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have a region. | Only this one has a status in a region and text in a status. Only A11yRatingDisplay has an icon in a region, room for content in a region and text in a region. |
| [A11yKbd](spark-a11ykbd.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have a region. | Only this one can appear only sometimes, and has a status in a region and text in a status. Only A11yKbd has text in a region. |
| [A11yTag](spark-a11ytag.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have a region. | Only this one can appear only sometimes, and has a status in a region and text in a status. Only A11yTag has text in a region. |
| [A11yIcon](spark-a11yicon.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have a region. | Only this one has a status in a region and text in a status. Only A11yIcon has an icon that can draw a picture, and has an icon in a region and text in a region. |
| [A11ySkeleton](spark-a11yskeleton.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have a region. | Only this one has a status in a region and text in a status. Only A11ySkeleton can be hidden, and has text in a region. |
| [Spinner](spark-ui-components-spinner.md) | @spark-ui/components | React | 74.7 | Both can appear only sometimes, have text that can show content, and have text in a status and a status. | This one is a region and Spinner is a status. Only this one has a status in a region. |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Only this one has a status in a region, text in a status and a region. Only AccordionDemo has text. Not found in AccordionDemo: what it is for. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both can appear only sometimes, and have text that can show content. | This one is a region and AvatarFallback is text. Only this one has a status in a region and text in a status. |
