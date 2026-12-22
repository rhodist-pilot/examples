---
name: A11ySkeleton
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Skeleton.tsx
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
rhodist version: source-28849daf2d67
---

# A11ySkeleton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11ySkeleton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["A11ySkeleton"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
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
  p0["Skeleton"] --> c["A11ySkeleton"]
  p1["Skeleton.Circle"] --> c
  p2["Skeleton.Line"] --> c
  p3["Skeleton.Rectangle"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11ySkeleton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11ySkeleton: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb.Separator: [0.52, 0.91]
    A11yKbd: [0.51, 0.45]
    A11yTag: [0.51, 0.45]
    A11ySpinner: [0.50, 0.50]
    A11yRatingDisplay: [0.49, 0.58]
    A11yIcon: [0.48, 0.50]
    ComboboxItemIndicator: [0.41, 0.88]
    SegmentedControl.Indicator: [0.41, 0.86]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb.Separator](spark-ui-components-breadcrumb-separator.md) | @spark-ui/components | React | 82.2 | Both can be hidden and appear only sometimes, and have text that can show content. | Only Breadcrumb.Separator has an icon that can show content and draw a picture. Not found in Breadcrumb.Separator: what it is for and what it is made of. |
| [A11yKbd](spark-a11ykbd.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only this one can be hidden and appear only sometimes. |
| [A11yTag](spark-a11ytag.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only this one can be hidden and appear only sometimes. |
| [A11ySpinner](spark-a11yspinner.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have a region. | Only this one can be hidden, and has text in a region. Only A11ySpinner has a status in a region and text in a status. |
| [A11yRatingDisplay](spark-a11yratingdisplay.md) | spark | React | 62.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have text in a region and a region. | Only this one can be hidden. Only A11yRatingDisplay has an icon in a region, room for content in a region and room for content in text. |
| [A11yIcon](spark-a11yicon.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have text in a region and a region. | Only this one can be hidden. Only A11yIcon has an icon that can draw a picture, and has an icon in a region. |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can be hidden and appear only sometimes, and have text that can show content. | Only ComboboxItemIndicator has text that can be hidden. Not found in ComboboxItemIndicator: what it is for and what it is made of. |
| [SegmentedControl.Indicator](spark-ui-components-segmentedcontrol-indicator.md) | @spark-ui/components | React | 79.4 | Both can be hidden and appear only sometimes, and have text that can show content. | Only SegmentedControl.Indicator has text that can be hidden. Not found in SegmentedControl.Indicator: what it is for and what it is made of. |
