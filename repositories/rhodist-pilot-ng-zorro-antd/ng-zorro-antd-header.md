---
name: Header
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/header/header.component.ts
framework: Angular
written or installed: written
owner: none
score: 58.5
findings:
  - border tokens
  - button name
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - import hygiene
  - shadow tokens
  - spacing tokens
  - ssr compatibility
  - state coverage
  - test existence
  - text overflow handling
  - theme compatibility
  - translatable text
  - typography tokens
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Header

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Header
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Header"]{0.9048, 0.2134, 1.0000, 0.1000, 0.0000, 1.0000, 0.9167, 1.0000, 0.3704, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Hardcoded values.** The styles contain 45 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._
- **Shadow tokens.** Some shadows are hardcoded, so they won't change with the design system. Use design tokens for shadows. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Code Quality

- **Import structure.** The code has 10 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 8.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["app-github-btn"] --> c["Header"]
  c --> u0["App"]
```

**Components built on Header**

- [App](ng-zorro-antd-app.md)

## Similarity

```mermaid
quadrantChart
    title Header
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Header: [0.93, 0.50] radius: 8, color: #1a7f37
    App: [0.49, 0.47]
    NzCodeBox: [0.46, 0.54]
    Footer: [0.45, 0.64]
    GithubButton: [0.42, 0.67]
    DocPageHeader: [0.42, 0.55]
    A11yLinkBox: [0.39, 0.52]
    A11yCard: [0.35, 0.52]
    SiteHeader: [0.32, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [App](ng-zorro-antd-app.md) | ng-zorro-antd | Angular | 56.4 | Both have a link that can be hidden, take focus, open somewhere else and show content. | Only App has a list item that can be pressed and show content, and has a region that can show content. Not found in App: what it is for. |
| [NzCodeBox](ng-zorro-antd-nzcodebox.md) | ng-zorro-antd | Angular | 60.7 | Both are regions. Both can show an image or media and carry a label, and have a link that can open somewhere else and go somewhere. | Only this one has a link that can be hidden and take focus, and has text that can be hidden. Only NzCodeBox has text that can be pressed and show content. |
| [Footer](ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both can carry a label, and have a link that can open somewhere else, show content and go somewhere. | Only this one has a link that can be hidden and take focus, and has an image that can show an image or media. Only Footer has text that can show content, and has text in a region. |
| [GithubButton](ng-zorro-antd-githubbutton.md) | ng-zorro-antd | Angular | 68.6 | Both have a link that can be hidden, take focus, open somewhere else and show content. | This one is a region and GithubButton is a link. Only this one has an image that can show an image or media and carry a label, and has a button that can be pressed. |
| [DocPageHeader](../rhodist-pilot-bits-ui/docs-docpageheader.md) | docs | Svelte | 61.6 | Both are regions. Both have a link that can open somewhere else and go somewhere, have text that can be hidden, and have a button that can be pressed. | Only this one has a link that can be hidden, take focus and show content. Only DocPageHeader has a button that can react to hover and react to focus, and has a region that can show content. |
| [A11yLinkBox](../rhodist-pilot-spark-web/spark-a11ylinkbox.md) | spark | React | 59.7 | Both are regions. Both have a link that can show content and go somewhere, have an image that can show an image or media, and have a button that can be pressed. | Only this one has a link that can be hidden, take focus and open somewhere else. Only A11yLinkBox has a button that can announce changes, show that it is busy and be disabled. |
| [A11yCard](../rhodist-pilot-spark-web/spark-a11ycard.md) | spark | React | 59.7 | Both are regions. Both have a link that can show content and go somewhere, and have a link in a region and a button in a region. | Only this one has a link that can be hidden, take focus and open somewhere else. Only A11yCard has a link in text, text in a region and room for content in a link. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both are regions. Both can be pressed, have a link that can show content and go somewhere, and have a link in a region. | Only this one has a link that can be hidden, take focus and open somewhere else. Only SiteHeader has a link that can be pressed, has a heading that can show content, and has text that can show content. |
