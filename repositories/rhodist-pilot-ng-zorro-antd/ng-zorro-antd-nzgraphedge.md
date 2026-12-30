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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: edge, edgeType, customTemplate. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 8.5 KB of code from outside its repository, mostly from d3-shape, d3-path. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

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
    ColorView: [0.31, 0.63]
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
| [ColorView](../rhodist-pilot-spark-ios/sparkdemo-colorview.md) | SparkDemo | SwiftUI | 76.1 | Both can go somewhere and appear only sometimes. | Only this one can show content. Only ColorView has a list in a link, a link in a list and a region in a list. Not found in this one: what it is for. |
| [A11yCard](../rhodist-pilot-spark-web/spark-a11ycard.md) | spark | React | 59.7 | Both can go somewhere and show content. | Only this one can appear only sometimes. Only A11yCard has a link in a region, a link in text and a button in a region. Not found in this one: what it is for. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both can go somewhere and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 57.4 | Both can go somewhere and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
