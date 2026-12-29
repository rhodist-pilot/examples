---
name: ComponentsOverview
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/components-overview/components-overview.component.ts
framework: Angular
written or installed: written
owner: none
score: 52.32
findings:
  - border tokens
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few hardcoded values
  - form integration
  - import hygiene
  - labels from page
  - loading state handling
  - pluralization
  - shadow tokens
  - spacing tokens
  - state coverage
  - test existence
  - text overflow handling
  - theme compatibility
  - translatable text
  - typography tokens
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComponentsOverview

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComponentsOverview
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ComponentsOverview"]{0.8500, 0.0444, 1.0000, 0.1000, 0.0000, 1.0000, 0.9167, 1.0000, 0.1633, 0.0000, 0.6000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Shadow tokens.** Some shadows are hardcoded, so they won't change with the design system. Use design tokens for shadows. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 15 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 4 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 11 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title ComponentsOverview
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComponentsOverview: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCodeBox: [0.36, 0.64]
    SiteHeader: [0.35, 0.61]
    Footer: [0.35, 0.74]
    A11YLabel: [0.32, 0.86]
    Header: [0.32, 0.60]
    A11yLinkBox: [0.31, 0.62]
    A11yToast: [0.31, 0.59]
    NavBottom: [0.31, 0.73]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzCodeBox](ng-zorro-antd-nzcodebox.md) | ng-zorro-antd | Angular | 60.7 | Both are regions. Both can go somewhere, show an image or media and carry a label. | Only this one has a text field that can show a hint and change a value. Only NzCodeBox has a link that can open somewhere else, and has text that can be pressed and show content. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both are regions. Both can go somewhere, have a heading that can show content, and have a heading in a region and text in a region. | Only this one has a text field that can show a hint and change a value, and has an image that can show an image or media. Only SiteHeader has a link that can be pressed and show content, and has text that can show content. |
| [Footer](ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both can go somewhere and carry a label, and have text in a region. | Only this one has a heading that can show content, and has a text field that can show a hint and change a value. Only Footer has a link that can open somewhere else and show content, and has text that can show content. |
| [A11YLabel](../rhodist-pilot-spark-ios/spark-a11ylabel.md) | Spark | UIKit | 73.7 | Both are regions. Both can show content, have a text field that can show a hint, and have a text field in a region and a region. | Only this one can go somewhere, has a heading that can show content, and has a text field that can change a value. Only A11YLabel can be hidden, and has a text field that can be required. |
| [Header](ng-zorro-antd-header.md) | ng-zorro-antd | Angular | 58.5 | Both are regions. Both can go somewhere and appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has a heading that can show content, and has a text field that can show a hint and change a value. Only Header has a link that can be hidden, take focus and open somewhere else. |
| [A11yLinkBox](../rhodist-pilot-spark-web/spark-a11ylinkbox.md) | spark | React | 59.7 | Both are regions. Both can go somewhere and appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has a text field that can show a hint and change a value. Only A11yLinkBox has a button that can announce changes and show that it is busy, and has a link that can show content. |
| [A11yToast](../rhodist-pilot-spark-web/spark-a11ytoast.md) | spark | React | 57.5 | Both are regions. Both can carry a label, have a heading that can show content, and have a heading in a region. | Only this one can go somewhere, and has a text field that can show a hint and change a value. Only A11yToast has a region that can react to focus, react to hover and be pressed. |
| [NavBottom](ng-zorro-antd-navbottom.md) | ng-zorro-antd | Angular | 66.0 | Both are regions. Both can go somewhere, appear only sometimes and show content, and have a region. | Only this one has a text field that can show a hint and change a value, and has an image that can show an image or media. |
