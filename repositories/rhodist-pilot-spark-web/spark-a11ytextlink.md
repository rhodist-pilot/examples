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
rhodist version: source-28849daf2d67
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

- **Translatable text.** Wrap the 5 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
