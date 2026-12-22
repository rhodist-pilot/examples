---
name: NzGraphEdge
repository: rhodist-pilot/ng-zorro-antd
source: components/graph/graph-edge.component.ts
framework: Angular
written or installed: written
owner: none
score: 68.4
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzGraphEdge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzGraphEdge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzGraphEdge"]{1.0000, 0.8000, 0.0000, 0.4000, 0.5952, 1.0000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: edge, edgeType, customTemplate. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 8.5 KB of code from outside its repository, most of it from d3-shape, d3-path. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzGraphEdge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzGraphEdge: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yTextLink: [0.32, 0.27]
    DocsPager: [0.32, 0.39]
    MenuLinkItem: [0.32, 0.81]
    RouterLinkStub: [0.32, 0.61]
    ColorView: [0.31, 0.58]
    A11yCard: [0.26, 0.35]
    Link · repo/ssr-testing: [0.26, 0.32]
    Link · repo/ssr-testing: [0.26, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both can go somewhere, appear only sometimes and show content. | Only A11yTextLink has a link in text, text in a region and room for content in a link. Not found in this one: what it is for. |
| [DocsPager](../rhodist-pilot-bits-ui/docs-docspager.md) | docs | Svelte | 61.6 | Both can go somewhere, appear only sometimes and show content. | Only DocsPager has text in a link. Not found in either: what it is for. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both can go somewhere, appear only sometimes and show content. | Not found in this one: what it is for. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both can go somewhere, appear only sometimes and show content. | Not found in this one: what it is for. |
| [ColorView](../rhodist-pilot-spark-ios/sparkdemo-colorview.md) | SparkDemo | SwiftUI | 72.9 | Both can go somewhere and appear only sometimes. | Only this one can show content. Only ColorView has a list in a link, a link in a list and a region in a list. Not found in this one: what it is for. |
| [A11yCard](../rhodist-pilot-spark-web/spark-a11ycard.md) | spark | React | 59.7 | Both can go somewhere and show content. | Only this one can appear only sometimes. Only A11yCard has a link in a region, a link in text and a button in a region. Not found in this one: what it is for. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both can go somewhere and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 57.4 | Both can go somewhere and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
