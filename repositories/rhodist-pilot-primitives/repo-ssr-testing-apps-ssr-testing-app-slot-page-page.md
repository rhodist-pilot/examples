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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 45 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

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
