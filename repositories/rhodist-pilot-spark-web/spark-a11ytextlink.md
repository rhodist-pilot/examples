---
name: A11yTextLink
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/TextLink.tsx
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
rhodist version: source-253f0ffe9790
---

# A11yTextLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yTextLink
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yTextLink"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 5 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["A11yTextLink"]
  p1["LinkSVG"] --> c
  p2["TextLink"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yTextLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yTextLink: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yCard: [0.69, 0.58]
    Footer: [0.57, 0.70]
    SiteHeader: [0.55, 0.58]
    NavBottom: [0.52, 0.69]
    MenuLinkItem: [0.49, 0.97]
    RouterLinkStub: [0.49, 0.84]
    TextLink: [0.47, 0.97]
    Breadcrumb.Link: [0.45, 0.91]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yCard](spark-a11ycard.md) | spark | React | 59.7 | Both are regions. Both have a link that can show content and go somewhere, and have a link in text and text in a region. | Only this one can appear only sometimes, and has text that can show content. Only A11yCard has a link in a region, a button in a region and text in a button. |
| [Footer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both have a link that can show content and go somewhere, have text that can show content, and have text in a region. | Only Footer can carry a label, and has a link that can open somewhere else. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both are regions. Both have a link that can show content and go somewhere, have text that can show content, and have text in a region. | Only this one has a link in text and text in a link. Only SiteHeader has a link that can be pressed, has a heading that can show content, and has a link in a region. |
| [NavBottom](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-navbottom.md) | ng-zorro-antd | Angular | 66.0 | Both are regions. Both can go somewhere, appear only sometimes and show content, and have a region. | Only this one has a link in text, room for content in a link and text in a link. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both can appear only sometimes, and have a link that can show content and go somewhere. | This one is a region and MenuLinkItem is a link. Only this one has text that can show content, and has a link in text and text in a region. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both can appear only sometimes, and have a link that can show content and go somewhere. | This one is a region and RouterLinkStub is a link. Only this one has text that can show content, and has a link in text and text in a region. |
| [TextLink](spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both have a link that can show content and go somewhere, and have room for content in a link. | This one is a region and TextLink is a link. Only this one has text that can show content, and has a link in text and text in a region. |
| [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both have a link that can show content and go somewhere, and have room for content in a link. | This one is a region and Breadcrumb.Link is a link. Only this one has a link in text, text in a region and text in a link. |
