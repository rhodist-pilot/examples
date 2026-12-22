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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAutoGenerate, nzSeparator, nzRouteLabel, nzRouteLabelFn, nzRouteFn. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 131268 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19539 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: nzAutoGenerate. _Effort: medium._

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
