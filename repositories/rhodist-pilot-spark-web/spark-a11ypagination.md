---
name: A11yPagination
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Pagination.tsx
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
rhodist version: source-28849daf2d67
---

# A11yPagination

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yPagination
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yPagination"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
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
- **Dependency weight.** The component delivers 102.7 KB of code from outside its repository, most of it from @zag-js/dom-query, @zag-js/utils, @zag-js/pagination. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
  p0["Pagination"] --> c["A11yPagination"]
  p1["Pagination.Ellipsis"] --> c
  p2["Pagination.Item"] --> c
  p3["Pagination.NextTrigger"] --> c
  p4["Pagination.Pages"] --> c
  p5["Pagination.PrevTrigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yPagination
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yPagination: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yLinkBox: [0.65, 0.45]
    A11yIconButton: [0.64, 0.50]
    A11yPopover: [0.63, 0.45]
    Pagination.FirstPageTrigger: [0.63, 0.84]
    Pagination.LastPageTrigger: [0.63, 0.84]
    Pagination.NextTrigger: [0.63, 0.84]
    Pagination.PrevTrigger: [0.63, 0.84]
    Pagination.Item: [0.60, 0.86]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yLinkBox](spark-a11ylinkbox.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a list item in a region, a link in a button and an icon in a list item. Only A11yLinkBox has an image that can show an image or media and carry a label, and has an article in a region. |
| [A11yIconButton](spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, and has a list item in a region and a link in a button. Only A11yIconButton has an icon in a region, a button in a region and text in a region. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, and has a link in a button and an icon in a list item. Only A11yPopover can carry a label, and has a button in a region and room for content in a region. |
| [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md) | @spark-ui/components | React | 82.9 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | This one is a region and Pagination.FirstPageTrigger is a list item. Only this one has a list item in a region, a link in a button and a navigation in a region. |
| [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md) | @spark-ui/components | React | 82.9 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | This one is a region and Pagination.LastPageTrigger is a list item. Only this one has a list item in a region, a link in a button and a navigation in a region. |
| [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md) | @spark-ui/components | React | 82.9 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | This one is a region and Pagination.NextTrigger is a list item. Only this one has a list item in a region, a link in a button and a navigation in a region. |
| [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) | @spark-ui/components | React | 82.9 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | This one is a region and Pagination.PrevTrigger is a list item. Only this one has a list item in a region, a link in a button and a navigation in a region. |
| [Pagination.Item](spark-ui-components-pagination-item.md) | @spark-ui/components | React | 84.2 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | This one is a region and Pagination.Item is a list item. Only this one has a list item in a region, an icon in a list item and a link in a list item. |
