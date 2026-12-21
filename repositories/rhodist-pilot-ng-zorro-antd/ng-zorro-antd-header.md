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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Hardcoded values.** Reduce the total hardcoded style values (45 found). Each one is a value that cannot respond to a token change. _Effort: small._
- **Shadow tokens.** Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 10 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 8.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
