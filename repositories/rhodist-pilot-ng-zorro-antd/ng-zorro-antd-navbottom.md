---
name: NavBottom
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/nav-bottom/nav-bottom.component.ts
framework: Angular
written or installed: written
owner: none
score: 66.02
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - import hygiene
  - loading state handling
  - ssr compatibility
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NavBottom

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavBottom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavBottom"]{1.0000, 1.0000, 0.1000, 0.0000, 1.0000, 0.9167, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `nav-bottom.component.ts:45`: Parameter '\_' is declared but never used.

#### Performance

- **Dependency weight.** The component brings in 3.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["NavBottom"] --> u0["App"]
```

**Components built on NavBottom**

- [App](ng-zorro-antd-app.md)

## Similarity

```mermaid
quadrantChart
    title NavBottom
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavBottom: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yTextLink: [0.52, 0.31]
    A11yCard: [0.45, 0.39]
    SiteHeader: [0.40, 0.39]
    Footer: [0.36, 0.51]
    Card.Type: [0.33, 0.79]
    ColorView: [0.33, 0.67]
    DocsPager: [0.32, 0.43]
    MenuLinkItem: [0.32, 0.85]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both are regions. Both can go somewhere, appear only sometimes and show content, and have a region. | Only A11yTextLink has a link in text, room for content in a link and text in a link. |
| [A11yCard](../rhodist-pilot-spark-web/spark-a11ycard.md) | spark | React | 59.7 | Both are regions. Both can go somewhere and show content, and have a region. | Only this one can appear only sometimes. Only A11yCard has a link in text, room for content in a link and text in a link. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both are regions. Both can go somewhere, appear only sometimes and show content, and have a region. | Only SiteHeader has a link that can be pressed, and has room for content in a link. |
| [Footer](ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both can go somewhere, appear only sometimes and show content, and have a region. | Only Footer can carry a label, and has a link that can open somewhere else. |
| [Card.Type](../rhodist-pilot-spark-web/spark-ui-components-card-type.md) | @spark-ui/components | React | 83.3 | Both are regions. Both can appear only sometimes and show content, and have a region. | Only this one can go somewhere. |
| [ColorView](../rhodist-pilot-spark-ios/sparkdemo-colorview.md) | SparkDemo | SwiftUI | 76.1 | Both can go somewhere and appear only sometimes, and have a region. | This one is a region and ColorView is a list. Only this one can show content. Only ColorView has a list in a link, a link in a list and a region in a list. |
| [DocsPager](../rhodist-pilot-bits-ui/docs-docspager.md) | docs | Svelte | 61.6 | Both can go somewhere, appear only sometimes and show content. | Only this one has a region. Only DocsPager has text in a link and a link. Not found in DocsPager: what it is for. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both can go somewhere, appear only sometimes and show content. | This one is a region and MenuLinkItem is a link. |
