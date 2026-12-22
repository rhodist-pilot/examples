---
name: A11yBreadcrumb
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Breadcrumb.tsx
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

# A11yBreadcrumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yBreadcrumb
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yBreadcrumb"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
  p0["Breadcrumb"] --> c["A11yBreadcrumb"]
  p1["Breadcrumb.CurrentPage"] --> c
  p2["Breadcrumb.Item"] --> c
  p3["Breadcrumb.Link"] --> c
  p4["Breadcrumb.Separator"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yBreadcrumb
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yBreadcrumb: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yPagination: [0.42, 0.55]
    A11yProgressTracker: [0.39, 0.50]
    Footer: [0.37, 0.62]
    ComponentDecisionGuide: [0.35, 0.45]
    A11yTextLink: [0.35, 0.42]
    SiteHeader: [0.35, 0.49]
    A11yLinkBox: [0.34, 0.50]
    Breadcrumb.CurrentPage: [0.34, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both are regions. Both can be disabled, have a list that can show content, and have a link that can show content and go somewhere. | Only this one has a link that can mark the current item, has a navigation that can carry a label, and has a link in a region. Only A11yPagination has a button that can announce changes, show that it is busy and be disabled. |
| [A11yProgressTracker](spark-a11yprogresstracker.md) | spark | React | 59.7 | Both are regions. Both can mark the current item and be disabled, have a list that can show content, and have text that can show content. | Only this one has a link that can mark the current item and be disabled, and has a navigation that can carry a label. Only A11yProgressTracker has a list item that can mark the current item, has a button that can carry a label, and has text that can be hidden. |
| [Footer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both can carry a label, have a link that can show content and go somewhere, and have text that can show content. | Only this one has a link that can mark the current item and be disabled, and has a list that can show content. Only Footer has a link that can open somewhere else, and has text in a region. |
| [ComponentDecisionGuide](spark-componentdecisionguide.md) | spark | React | 56.5 | Both have a link that can mark the current item and be disabled, have a navigation that can carry a label, and have a list that can show content. | Only ComponentDecisionGuide has a button that can announce changes and show that it is busy, and has an image that can show an image or media. Not found in ComponentDecisionGuide: what it is for. |
| [A11yTextLink](spark-a11ytextlink.md) | spark | React | 54.6 | Both are regions. Both have a link that can show content and go somewhere, have text that can show content, and have room for content in a link. | Only this one has a link that can mark the current item, has a navigation that can carry a label, and has a list that can show content. Only A11yTextLink has a link in text, text in a region and text in a link. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both are regions. Both have a link that can show content and go somewhere, have text that can show content, and have a link in a region. | Only this one has a link that can mark the current item, has a navigation that can carry a label, and has a list that can show content. Only SiteHeader has a link that can be pressed, and has a heading in a region and an icon in a region. |
| [A11yLinkBox](spark-a11ylinkbox.md) | spark | React | 59.7 | Both are regions. Both can be disabled, have a link that can show content and go somewhere, and have text that can show content. | Only this one has a link that can mark the current item and be disabled, and has a navigation that can carry a label. Only A11yLinkBox has a button that can announce changes and show that it is busy, and has an image that can show an image or media. |
| [Breadcrumb.CurrentPage](spark-ui-components-breadcrumb-currentpage.md) | @spark-ui/components | React | 78.4 | Both have a link that can mark the current item, be disabled, show content and go somewhere. | This one is a region and Breadcrumb.CurrentPage is a link. Only this one has a navigation that can carry a label, has a list that can show content, and has a list item that can show content. |
