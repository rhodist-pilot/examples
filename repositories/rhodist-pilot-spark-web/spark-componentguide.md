---
name: ComponentGuide
repository: rhodist-pilot/spark-web
source: documentation/helpers/ComponentDecisionTree/ComponentGuide.tsx
framework: React
written or installed: written
owner: none
score: 56.27
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - license compatibility
  - pluralization
  - simple functions
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComponentGuide

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComponentGuide
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ComponentGuide"]{1.0000, 1.0000, 0.7500, 0.0714, 0.0000, 0.4286, 0.8167, 0.6486, 0.2000, 0.0000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: tree, components. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["ComponentGuide"]
  p1["TextLink"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ComponentGuide
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComponentGuide: [0.93, 0.50] radius: 8, color: #1a7f37
    Pagination.Item: [0.54, 0.97]
    Pagination.FirstPageTrigger: [0.50, 0.94]
    Pagination.LastPageTrigger: [0.50, 0.94]
    Pagination.NextTrigger: [0.50, 0.94]
    Pagination.PrevTrigger: [0.50, 0.94]
    A11yLinkBox: [0.47, 0.56]
    A11yPagination: [0.47, 0.60]
    A11yPopover: [0.46, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Pagination.Item](spark-ui-components-pagination-item.md) | @spark-ui/components | React | 84.2 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a navigation that can carry a label, has text that can be hidden, and has text in a navigation. Only Pagination.Item has a link in a button, a button in a list item and a list item. Not found in this one: what it is for. |
| [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md) | @spark-ui/components | React | 82.9 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a navigation that can carry a label, has text that can be hidden, and has text in a navigation. Only Pagination.FirstPageTrigger has an icon in a list item, a link in a list item and an icon in a link. Not found in this one: what it is for. |
| [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md) | @spark-ui/components | React | 82.9 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a navigation that can carry a label, has text that can be hidden, and has text in a navigation. Only Pagination.LastPageTrigger has an icon in a list item, a link in a list item and an icon in a link. Not found in this one: what it is for. |
| [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md) | @spark-ui/components | React | 82.9 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a navigation that can carry a label, has text that can be hidden, and has text in a navigation. Only Pagination.NextTrigger has an icon in a list item, a link in a list item and an icon in a link. Not found in this one: what it is for. |
| [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) | @spark-ui/components | React | 82.9 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a navigation that can carry a label, has text that can be hidden, and has text in a navigation. Only Pagination.PrevTrigger has an icon in a list item, a link in a list item and an icon in a link. Not found in this one: what it is for. |
| [A11yLinkBox](spark-a11ylinkbox.md) | spark | React | 59.7 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a navigation that can carry a label, has text that can be hidden, and has text in a navigation. Only A11yLinkBox has an image that can show an image or media and carry a label, and has an article in a region. Not found in this one: what it is for. |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a navigation that can carry a label, has text that can be hidden, and has text in a navigation. Only A11yPagination has a list that can show content, and has a list item in a region and a link in a button. Not found in this one: what it is for. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, has text that can be hidden, and has a navigation. Only A11yPopover has a region that can show content, and has a button in a region and room for content in a region. Not found in this one: what it is for. |
