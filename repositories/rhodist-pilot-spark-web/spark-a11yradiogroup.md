---
name: A11yRadioGroup
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/RadioGroup.tsx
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
rhodist version: source-42e1f44fabbe
---

# A11yRadioGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yRadioGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yRadioGroup"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 8 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
- **Dependency weight.** The component delivers 65.0 KB of code from outside its repository, most of it from @radix-ui/react-collection, @radix-ui/react-radio-group, @radix-ui/react-roving-focus. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FormField"] --> c["A11yRadioGroup"]
  p1["FormField.ErrorMessage"] --> c
  p2["FormField.Label"] --> c
  p3["RadioGroup"] --> c
  p4["RadioGroup.Radio"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yRadioGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yRadioGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRatingDisplay: [0.39, 0.63]
    A11ySkeleton: [0.35, 0.55]
    A11ySpinner: [0.34, 0.55]
    Card.Type: [0.34, 0.97]
    CalendarHeader: [0.33, 0.59]
    A11yIcon: [0.33, 0.55]
    AccordionMountAnimationTest: [0.32, 0.79]
    AccordionMultiTest: [0.32, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yRatingDisplay](spark-a11yratingdisplay.md) | spark | React | 62.5 | Both are regions. Both can appear only sometimes, and have room for content in a region, text in a region and a region. | Only A11yRatingDisplay has text that can show content, has an icon that can show content, and has an icon in a region. |
| [A11ySkeleton](spark-a11yskeleton.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes and show content, and have text in a region and a region. | Only this one has room for content in a region and room for content in text. Only A11ySkeleton can be hidden, and has text that can show content. |
| [A11ySpinner](spark-a11yspinner.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes and show content, and have a region and text. | Only this one has room for content in a region, text in a region and room for content in text. Only A11ySpinner has text that can show content, and has a status in a region and text in a status. |
| [Card.Type](spark-ui-components-card-type.md) | @spark-ui/components | React | 83.3 | Both are regions. Both can appear only sometimes and show content, and have room for content in a region and a region. | Only this one has text in a region and room for content in text. Only Card.Type has a region that can show content. |
| [CalendarHeader](../rhodist-pilot-bits-ui/bits-ui-calendarheader.md) | bits-ui | Svelte | 60.2 | Both are regions. Both can appear only sometimes and show content, and have room for content in a region and a region. | Only this one has text in a region and room for content in text. Only CalendarHeader has a region that can show content, and has room for content. |
| [A11yIcon](spark-a11yicon.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes and show content, and have text in a region and a region. | Only this one has room for content in a region and room for content in text. Only A11yIcon has text that can show content, has an icon that can draw a picture, and has an icon in a region. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in AccordionMultiTest: what it is for and what it is made of. |
