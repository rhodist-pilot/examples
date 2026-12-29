---
name: A11yTag
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Tag.tsx
framework: React
written or installed: written
owner: none
score: 54.61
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
rhodist version: source-104857db1256
---

# A11yTag

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yTag
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yTag"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
  p0["Tag"] --> c["A11yTag"]
```

## Similarity

```mermaid
quadrantChart
    title A11yTag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yTag: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yKbd: [0.69, 0.50]
    A11ySpinner: [0.52, 0.55]
    A11yVisuallyHidden: [0.51, 0.58]
    A11ySkeleton: [0.51, 0.55]
    A11yRatingDisplay: [0.49, 0.63]
    A11yIcon: [0.47, 0.55]
    IconButtonNestedSlottable: [0.45, 0.43]
    AlertDialog.Description: [0.41, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yKbd](spark-a11ykbd.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have text in a region and a region. | — |
| [A11ySpinner](spark-a11yspinner.md) | spark | React | 57.5 | Both are regions. Both have text that can show content, and have a region. | Only this one has text in a region. Only A11ySpinner can appear only sometimes, and has a status in a region and text in a status. |
| [A11yVisuallyHidden](spark-a11yvisuallyhidden.md) | spark | React | 59.7 | Both are regions. Both have text that can show content, and have a region. | Only this one has text in a region. Only A11yVisuallyHidden has a button in a region, an icon in text and text in a button. |
| [A11ySkeleton](spark-a11yskeleton.md) | spark | React | 57.5 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only A11ySkeleton can be hidden and appear only sometimes. |
| [A11yRatingDisplay](spark-a11yratingdisplay.md) | spark | React | 62.5 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only A11yRatingDisplay can appear only sometimes, and has an icon in a region and room for content in a region. |
| [A11yIcon](spark-a11yicon.md) | spark | React | 57.5 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only A11yIcon can appear only sometimes, has an icon that can draw a picture, and has an icon in a region. |
| [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-iconbuttonnestedslottable.md) | @repo/ssr-testing | React | 50.2 | Both have text that can show content. | Not found in IconButtonNestedSlottable: what it is for. |
| [AlertDialog.Description](spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | This one is a region and AlertDialog.Description is text. Only this one has text in a region. |
