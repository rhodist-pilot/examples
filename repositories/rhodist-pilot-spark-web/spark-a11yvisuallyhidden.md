---
name: A11yVisuallyHidden
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/VisuallyHidden.tsx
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
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# A11yVisuallyHidden

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yVisuallyHidden
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yVisuallyHidden"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
- **Dependency weight.** The component brings in 5.1 KB of code from outside its repository, mostly from @radix-ui/react-slot, @radix-ui/react-compose-refs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Check"] --> c["A11yVisuallyHidden"]
  p1["VisuallyHidden"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yVisuallyHidden
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yVisuallyHidden: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRatingDisplay: [0.56, 0.55]
    A11yKbd: [0.51, 0.42]
    A11yTag: [0.51, 0.42]
    A11yIcon: [0.46, 0.46]
    A11ySpinner: [0.45, 0.46]
    Combobox.ItemIndicator: [0.39, 0.85]
    Dropdown.ItemIndicator: [0.39, 0.85]
    A11ySkeleton: [0.39, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yRatingDisplay](spark-a11yratingdisplay.md) | spark | React | 62.5 | Both are regions. Both have text that can show content, have an icon that can show content, and have a region. | Only this one has a button in a region, an icon in text and text in a button. Only A11yRatingDisplay has an icon in a region, room for content in a region and text in a region. |
| [A11yKbd](spark-a11ykbd.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have a region. | Only this one has a button in a region, an icon in text and text in a button. Only A11yKbd has text in a region. |
| [A11yTag](spark-a11ytag.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have a region. | Only this one has a button in a region, an icon in text and text in a button. Only A11yTag has text in a region. |
| [A11yIcon](spark-a11yicon.md) | spark | React | 57.5 | Both are regions. Both have text that can show content, have an icon that can draw a picture, and have a region. | Only this one has a button in a region, an icon in text and text in a button. Only A11yIcon can appear only sometimes, and has an icon in a region and text in a region. |
| [A11ySpinner](spark-a11yspinner.md) | spark | React | 57.5 | Both are regions. Both have text that can show content, and have a region. | Only this one has a button in a region, an icon in text and text in a button. Only A11ySpinner can appear only sometimes, and has a status in a region and text in a status. |
| [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md) | @spark-ui/components | React | 80.8 | Both have text that can show content, have an icon that can show content, and have an icon in text. | This one is a region and Combobox.ItemIndicator is text. Only this one has a button in a region and text in a button. Only Combobox.ItemIndicator can appear only sometimes, and has room for content in text. |
| [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) | @spark-ui/components | React | 80.4 | Both have text that can show content, have an icon that can show content, and have an icon in text. | This one is a region and Dropdown.ItemIndicator is text. Only this one has a button in a region and text in a button. Only Dropdown.ItemIndicator can appear only sometimes, and has room for content in text. |
| [A11ySkeleton](spark-a11yskeleton.md) | spark | React | 57.5 | Both are regions. Both have text that can show content, and have a region. | Only this one has a button in a region, an icon in text and text in a button. Only A11ySkeleton can be hidden and appear only sometimes, and has text in a region. |
