---
name: A11yCard
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Card.tsx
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
rhodist version: source-253f0ffe9790
---

# A11yCard

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yCard
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yCard"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
  p0["Card"] --> c["A11yCard"]
  p1["Card.Content"] --> c
  p2["LinkBox"] --> c
  p3["LinkBox.Link"] --> c
  p4["LinkBox.Raised"] --> c
  p5["TextLink"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yCard
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yCard: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yTextLink: [0.69, 0.42]
    TextLink: [0.57, 0.90]
    Link · repo/ssr-testing: [0.56, 0.46]
    Link · repo/ssr-testing: [0.56, 0.46]
    LinkBox.Link: [0.56, 0.84]
    MenuLinkItem: [0.52, 0.96]
    RouterLinkStub: [0.52, 0.75]
    Footer: [0.50, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yTextLink](spark-a11ytextlink.md) | spark | React | 54.6 | Both are regions. Both have a link that can show content and go somewhere, and have a link in text and text in a region. | Only this one has a link in a region, a button in a region and text in a button. Only A11yTextLink can appear only sometimes, and has text that can show content. |
| [TextLink](spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both have a link that can show content and go somewhere, and have room for content in a link. | This one is a region and TextLink is a link. Only this one has a link in a region, a link in text and a button in a region. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both have a link that can show content and go somewhere. | This one is a region and Link · @repo/ssr-testing is a link. Only this one has a link in a region, a link in text and a button in a region. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 57.4 | Both have a link that can show content and go somewhere. | This one is a region and Link · @repo/ssr-testing is a link. Only this one has a link in a region, a link in text and a button in a region. |
| [LinkBox.Link](spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 80.0 | Both have a link that can show content and go somewhere. | This one is a region and LinkBox.Link is a link. Only this one has a link in a region, a link in text and a button in a region. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both have a link that can show content and go somewhere. | This one is a region and MenuLinkItem is a link. Only this one has a link in a region, a link in text and a button in a region. Only MenuLinkItem can appear only sometimes. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both have a link that can show content and go somewhere. | This one is a region and RouterLinkStub is a link. Only this one has a link in a region, a link in text and a button in a region. Only RouterLinkStub can appear only sometimes. |
| [Footer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both have a link that can show content and go somewhere, and have text in a region and a region. | Only Footer can carry a label, has a link that can open somewhere else, and has text that can show content. |
