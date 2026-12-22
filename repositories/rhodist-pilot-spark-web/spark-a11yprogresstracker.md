---
name: A11yProgressTracker
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/ProgressTracker.tsx
framework: React
written or installed: written
owner: none
score: 59.71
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
rhodist version: source-28849daf2d67
---

# A11yProgressTracker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yProgressTracker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yProgressTracker"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 9 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ProgressTracker"] --> c["A11yProgressTracker"]
  p1["ProgressTracker.Step"] --> c
  p2["ProgressTracker.StepIndicator"] --> c
  p3["ProgressTracker.StepLabel"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yProgressTracker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yProgressTracker: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTracker.Step: [0.44, 0.90]
    A11yDropdown: [0.43, 0.50]
    OneSlidePerMove: [0.39, 0.57]
    TwoSlidesPerPage: [0.39, 0.57]
    A11yBreadcrumb: [0.39, 0.50]
    A11yPagination: [0.38, 0.55]
    A11yChip: [0.38, 0.39]
    A11yPopover: [0.37, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressTracker.Step](spark-ui-components-progresstracker-step.md) | @spark-ui/components | React | 83.7 | Both have a list item that can mark the current item, and have a button that can carry a label, be disabled and be pressed. | This one is a region and ProgressTracker.Step is a list item. Only this one has a list that can show content, and has text that can be hidden and show content. Only ProgressTracker.Step has room for content in a button. |
| [A11yDropdown](spark-a11ydropdown.md) | spark | React | 59.7 | Both are regions. Both have a list that can show content, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has text that can be hidden, and has a list in a navigation. Only A11yDropdown has a list item that can be selected, carry a label and show content. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has text that can be hidden, and has a navigation in a region. Only OneSlidePerMove has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has text that can be hidden, and has a navigation in a region. Only TwoSlidesPerPage has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [A11yBreadcrumb](spark-a11ybreadcrumb.md) | spark | React | 59.7 | Both are regions. Both can mark the current item and be disabled, have a list that can show content, and have text that can show content. | Only this one has a list item that can mark the current item, has a button that can carry a label, and has text that can be hidden. Only A11yBreadcrumb has a link that can mark the current item and be disabled, and has a navigation that can carry a label. |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both are regions. Both have a list that can show content, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has a button that can carry a label, and has text that can be hidden. Only A11yPagination has a button that can announce changes and show that it is busy, and has a link that can show content. |
| [A11yChip](spark-a11ychip.md) | spark | React | 52.9 | Both are regions. Both can be pressed, have a button that can carry a label and be disabled, and have text that can show content. | Only this one has a list item that can mark the current item, has a list that can show content, and has text that can be hidden. Only A11yChip has a button that can take focus and show content, and has text that can be pressed. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both can be hidden, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can mark the current item, has text that can be hidden, and has a list in a navigation. Only A11yPopover has a region that can show content, and has a button that can announce changes and show that it is busy. |
