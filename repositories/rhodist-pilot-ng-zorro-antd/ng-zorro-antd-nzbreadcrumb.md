---
name: NzBreadCrumb
repository: rhodist-pilot/ng-zorro-antd
source: components/breadcrumb/breadcrumb.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 77.65
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - pluralization
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzBreadCrumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzBreadCrumb
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzBreadCrumb"]{1.0000, 1.0000, 0.9200, 0.0000, 0.5385, 0.5952, 0.9167, 1.0000, 0.8000, 0.6000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzAutoGenerate, nzSeparator, nzRouteLabel, nzRouteLabelFn, nzRouteFn. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 131.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzAutoGenerate. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-breadcrumb-item"] --> c["NzBreadCrumb"]
```

## Similarity

```mermaid
quadrantChart
    title NzBreadCrumb
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzBreadCrumb: [0.93, 0.50] radius: 8, color: #1a7f37
    MobileLink: [0.50, 0.36]
    SiteHeader: [0.50, 0.19]
    MobileNav: [0.45, 0.10]
    A11yTextLink: [0.45, 0.12]
    Widget: [0.45, 0.03]
    Link · naive-ui: [0.40, 0.48]
    Layout: [0.39, 0.03]
    Link · next: [0.39, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both have a link that can be pressed, show content and go somewhere. | Only this one can appear only sometimes, has text that can show content, and has a link in text. Only MobileLink has room for content in a link and a link. Not found in this one: what it is for. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both have a link that can be pressed, show content and go somewhere, and have text that can show content. | Only this one has a link in text, room for content in text and text. Only SiteHeader has a heading that can show content, and has a link in a region and a heading in a region. Not found in this one: what it is for. |
| [MobileNav](../rhodist-pilot-bits-ui/docs-mobilenav.md) | docs | Svelte | 53.5 | Both can appear only sometimes, and have a link that can be pressed, show content and go somewhere. | Only this one has text that can show content, and has a link in text. Only MobileNav has a heading that can show content, and has room for content in a link. Not found in either: what it is for. |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both have a link that can show content and go somewhere, have text that can show content, and have a link in text. | Only this one has a link that can be pressed, and has room for content in text. Only A11yTextLink has text in a region, room for content in a link and text in a link. Not found in this one: what it is for. |
| [Widget](../rhodist-pilot-known-components/fixture-scoring-button-bad-widget.md) | @fixture/scoring-button-bad | React | 33.4 | Both can be pressed, have a link that can go somewhere, and have text that can show content. | Only this one can appear only sometimes, has a link that can show content, and has room for content in text. Not found in either: what it is for. |
| [Link · naive-ui](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both have a link that can be pressed, show content and go somewhere. | Only this one can appear only sometimes, has text that can show content, and has a link in text. Only Link · naive-ui has a link that can carry a label, and has room for content in a link. Not found in this one: what it is for. |
| [Layout](../rhodist-pilot-primitives/repo-ssr-testing-layout.md) | @repo/ssr-testing | React | 41.8 | Both can appear only sometimes, and have a link that can be pressed, show content and go somewhere. | Only this one has text that can show content, and has a link in text. Only Layout has a link that can react to hover, and has room for content in a link and a heading. Not found in either: what it is for. |
| [Link · next](../vercel-next-js/next-link.md) | next | React | 75.7 | Both can appear only sometimes, and have a link that can be pressed, show content and go somewhere. | Only this one has text that can show content, and has a link in text. Only Link · next has a link that can react to hover, and has room for content in a link. Not found in this one: what it is for. |
