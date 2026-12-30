---
name: Page
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/slot/page.tsx
framework: React
written or installed: written
owner: none
score: 53.05
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - no known vulnerabilities
  - state coverage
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

# Page

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Page"]{1.0000, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 45 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Client.Button"] --> c["Page"]
  p1["Client.ButtonNestedSlottable"] --> c
  p2["Client.ButtonSlottable"] --> c
  p3["Client.IconButtonNestedSlottable"] --> c
  p4["Client.Link"] --> c
  p5["Client.LinkButton"] --> c
  p6["Client.LinkSlottable"] --> c
  p7["Server.Button"] --> c
  p8["Server.ButtonNestedSlottable"] --> c
  p9["Server.ButtonSlottable"] --> c
  p10["4 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    Widget: [0.40, 0.17]
    NzFloatButton: [0.39, 0.76]
    NzFloatButtonTop: [0.39, 0.64]
    A11yTextLink: [0.38, 0.53]
    NzFloatButtonGroup: [0.37, 0.85]
    Breadcrumb.Link: [0.37, 0.94]
    NzBreadCrumb: [0.36, 0.91]
    Input.Search: [0.36, 0.89]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Widget](../rhodist-pilot-known-components/fixture-scoring-button-bad-widget.md) | @fixture/scoring-button-bad | React | 33.4 | Both can be pressed, have a link that can go somewhere, and have text that can show content. | Only this one has a link that can show content, and has a button that can show content. Not found in either: what it is for. |
| [NzFloatButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can show content and go somewhere, and have a button that can show content and be pressed. | Only this one has a separator, a heading and text. Only NzFloatButton can carry a label, and has a link that can open somewhere else and be pressed. Not found in either: what it is for. |
| [NzFloatButtonTop](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both have a link that can show content and go somewhere, and have a button that can show content and be pressed. | Only this one has a separator, a heading and text. Only NzFloatButtonTop can carry a label, and has a link that can open somewhere else and be pressed. Not found in either: what it is for. |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both have a link that can show content and go somewhere, have text that can show content, and have text in a link. | Only this one has a button that can show content and be pressed, and has a link in a button. Only A11yTextLink can appear only sometimes, and has a link in text and room for content in a link. Not found in this one: what it is for. |
| [NzFloatButtonGroup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both have a link that can show content and go somewhere, and have a button that can show content and be pressed. | Only NzFloatButtonGroup can react to hover, and has a link that can open somewhere else and be pressed. Not found in either: what it is for. |
| [Breadcrumb.Link](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both have a link that can show content and go somewhere. | Only this one has a button that can be pressed, and has a link in a button and a separator. Only Breadcrumb.Link has room for content in a link. Not found in this one: what it is for. |
| [NzBreadCrumb](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbreadcrumb.md) | ng-zorro-antd | Angular | 77.7 | Both can be pressed, have a link that can show content and go somewhere, and have text that can show content. | Only this one has a button that can show content and be pressed, and has a link in a button. Only NzBreadCrumb can appear only sometimes, has a link that can be pressed, and has a link in text. Not found in either: what it is for. |
| [Input.Search](../rhodist-pilot-ant-design/antd-input-search.md) | antd | React | 76.4 | Both have a link that can show content and go somewhere, and have a button that can show content and be pressed. | Only this one has a link in a button. Only Input.Search has a link that can take focus, be disabled and be pressed. Not found in either: what it is for. |
