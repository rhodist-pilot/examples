---
name: A11yIcon
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Icon.tsx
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
rhodist version: source-42e1f44fabbe
---

# A11yIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["A11yIcon"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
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

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["A11yIcon"]
```

## Similarity

```mermaid
quadrantChart
    title A11yIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRatingDisplay: [0.60, 0.58]
    A11ySpinner: [0.51, 0.50]
    A11ySkeleton: [0.48, 0.50]
    A11yKbd: [0.47, 0.45]
    A11yTag: [0.47, 0.45]
    A11yVisuallyHidden: [0.46, 0.54]
    Arrow: [0.37, 0.64]
    FloatingLayerArrow: [0.37, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yRatingDisplay](spark-a11yratingdisplay.md) | spark | React | 62.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have an icon in a region and text in a region. | Only A11yRatingDisplay has an icon that can show content, and has room for content in a region and room for content in text. |
| [A11ySpinner](spark-a11yspinner.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have a region. | Only this one has an icon that can draw a picture, and has an icon in a region and text in a region. Only A11ySpinner has a status in a region and text in a status. |
| [A11ySkeleton](spark-a11yskeleton.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have text in a region and a region. | Only this one has an icon that can draw a picture, and has an icon in a region. Only A11ySkeleton can be hidden. |
| [A11yKbd](spark-a11ykbd.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only this one can appear only sometimes, has an icon that can draw a picture, and has an icon in a region. |
| [A11yTag](spark-a11ytag.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only this one can appear only sometimes, has an icon that can draw a picture, and has an icon in a region. |
| [A11yVisuallyHidden](spark-a11yvisuallyhidden.md) | spark | React | 59.7 | Both are regions. Both have text that can show content, have an icon that can draw a picture, and have a region. | Only this one can appear only sometimes, and has an icon in a region and text in a region. Only A11yVisuallyHidden has a button in a region, an icon in text and text in a button. |
| [Arrow](../rhodist-pilot-bits-ui/bits-ui-arrow.md) | bits-ui | Svelte | 66.2 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | This one is a region and Arrow is text. Only this one has an icon in a region and text in a region. Only Arrow has an icon in text, room for content in text and room for content. |
| [FloatingLayerArrow](../rhodist-pilot-bits-ui/bits-ui-floatinglayerarrow.md) | bits-ui | Svelte | 61.3 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | This one is a region and FloatingLayerArrow is text. Only this one has an icon in a region and text in a region. Only FloatingLayerArrow has an icon in text, room for content in text and room for content. |
