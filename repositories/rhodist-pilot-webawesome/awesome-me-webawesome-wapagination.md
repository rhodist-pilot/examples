---
name: WaPagination
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/pagination/pagination.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.97
findings:
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - pluralization
  - simple functions
  - small files
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaPagination

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaPagination
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaPagination"]{1.0000, 1.0000, 0.8679, 0.2857, 0.8308, 0.1667, 0.8067, 0.5000, 0.8000, 0.4000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 151.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 30.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 17 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 381 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **On/off inputs.** Some on/off inputs look like one choice split into several: withEdges / withSummary. Combine them into a single input that lists the options. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: label. Add a type to each one. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaPagination
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaPagination: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yBreadcrumb: [0.33, 0.23]
    PurePanel: [0.31, 0.47]
    TourPanel: [0.31, 0.54]
    ComponentDecisionGuide: [0.31, 0.18]
    Overlay: [0.29, 0.54]
    FloatButtonGroup: [0.27, 0.50]
    Input.Search: [0.27, 0.51]
    ComponentGuide: [0.27, 0.17]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yBreadcrumb](../rhodist-pilot-spark-web/spark-a11ybreadcrumb.md) | spark | React | 59.7 | Both have a link that can mark the current item, be disabled and show content, and have a navigation that can carry a label. | Only this one has text that can mark the current item, has a button that can mark the current item, and has a link that can carry a label. Only A11yBreadcrumb can be hidden, has a list that can show content, and has a list item that can show content. Not found in this one: what it is for. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-tour-purepanel-purepanel.md) | antd | React | 74.4 | Both have a link that can be disabled, show content and go somewhere, and have a button that can carry a label. | Only this one has text that can mark the current item, has a button that can mark the current item, and has a link that can mark the current item. Only PurePanel has a link that can take focus and be pressed, and has text in a link. Not found in either: what it is for. |
| [TourPanel](../rhodist-pilot-ant-design/antd-tourpanel.md) | antd | React | 78.5 | Both have a link that can be disabled, show content and go somewhere, and have a button that can carry a label. | Only this one has text that can mark the current item, has a button that can mark the current item, and has a link that can mark the current item. Only TourPanel has a link that can take focus and be pressed, and has text in a link. Not found in either: what it is for. |
| [ComponentDecisionGuide](../rhodist-pilot-spark-web/spark-componentdecisionguide.md) | spark | React | 57.0 | Both have a link that can mark the current item, be disabled and show content, and have a navigation that can carry a label. | Only this one has text that can mark the current item, has a button that can mark the current item, and has a link that can carry a label. Only ComponentDecisionGuide has a list that can show content, has a button that can announce changes, and has a list item that can show content. Not found in either: what it is for. |
| [Overlay](../rhodist-pilot-ant-design/antd-components-popconfirm-purepanel-overlay.md) | antd | React | 78.5 | Both have a link that can be disabled, show content and go somewhere, and have a button that can be disabled. | Only this one has text that can mark the current item, has a button that can mark the current item, and has a link that can mark the current item. Only Overlay has a link that can take focus and be pressed, and has text in a link. Not found in either: what it is for. |
| [FloatButtonGroup](../rhodist-pilot-ant-design/antd-floatbuttongroup.md) | antd | React | 76.0 | Both have a link that can be disabled, show content and go somewhere, and have a button that can be disabled. | Only this one has text that can mark the current item, has a button that can mark the current item, and has a link that can mark the current item. Only FloatButtonGroup has a link that can take focus and be pressed, and has text that can carry a label. Not found in either: what it is for. |
| [Input.Search](../rhodist-pilot-ant-design/antd-input-search.md) | antd | React | 76.4 | Both have a link that can be disabled, show content and go somewhere, and have a button that can be disabled. | Only this one has text that can mark the current item, has a button that can mark the current item, and has a link that can mark the current item. Only Input.Search has a link that can take focus and be pressed, and has text in a link. Not found in either: what it is for. |
| [ComponentGuide](../rhodist-pilot-spark-web/spark-componentguide.md) | spark | React | 56.3 | Both have a navigation that can carry a label, have a link that can show content and go somewhere, and have a button that can be disabled. | Only this one has text that can mark the current item, has a button that can mark the current item, and has a link that can mark the current item. Only ComponentGuide has a button that can announce changes and show that it is busy, and has text that can be hidden. Not found in either: what it is for. |
