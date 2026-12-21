---
name: A11yRatingDisplay
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/RatingDisplay.tsx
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
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# A11yRatingDisplay

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yRatingDisplay
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yRatingDisplay"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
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

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["RatingDisplay"] --> c["A11yRatingDisplay"]
  p1["RatingDisplay.Count"] --> c
  p2["RatingDisplay.Stars"] --> c
  p3["RatingDisplay.Value"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yRatingDisplay
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yRatingDisplay: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yIcon: [0.60, 0.42]
    A11yVisuallyHidden: [0.56, 0.45]
    A11ySpinner: [0.55, 0.42]
    Select.Trigger: [0.50, 0.74]
    Combobox.ItemIndicator: [0.49, 0.81]
    Dropdown.ItemIndicator: [0.49, 0.80]
    A11ySkeleton: [0.49, 0.42]
    A11yKbd: [0.49, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yIcon](spark-a11yicon.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have an icon in a region and text in a region. | Only this one has an icon that can show content, and has room for content in a region and room for content in text. |
| [A11yVisuallyHidden](spark-a11yvisuallyhidden.md) | spark | React | 59.7 | Both are regions. Both have text that can show content, have an icon that can show content, and have a region. | Only this one has an icon in a region, room for content in a region and text in a region. Only A11yVisuallyHidden has a button in a region, an icon in text and text in a button. |
| [A11ySpinner](spark-a11yspinner.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have a region. | Only this one has an icon in a region, room for content in a region and text in a region. Only A11ySpinner has a status in a region and text in a status. |
| [Select.Trigger](spark-ui-components-select-trigger.md) | @spark-ui/components | React | 76.7 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has an icon in a region, room for content in a region and text in a region. Only Select.Trigger has text and an icon. Not found in Select.Trigger: what it is for. |
| [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md) | @spark-ui/components | React | 80.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | This one is a region and Combobox.ItemIndicator is text. Only this one has an icon in a region, room for content in a region and text in a region. Only Combobox.ItemIndicator has an icon in text. |
| [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) | @spark-ui/components | React | 80.4 | Both can appear only sometimes, have text that can show content, and have room for content in text. | This one is a region and Dropdown.ItemIndicator is text. Only this one has an icon in a region, room for content in a region and text in a region. Only Dropdown.ItemIndicator has an icon in text. |
| [A11ySkeleton](spark-a11yskeleton.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, have text that can show content, and have text in a region and a region. | Only this one has an icon in a region, room for content in a region and room for content in text. Only A11ySkeleton can be hidden. |
| [A11yKbd](spark-a11ykbd.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only this one can appear only sometimes, and has an icon in a region and room for content in a region. |
