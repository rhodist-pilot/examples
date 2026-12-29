---
name: TocTree
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/toc/toc-tree.svelte
framework: Svelte
written or installed: written
owner: none
score: 64.11
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - import hygiene
  - input documentation
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TocTree

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TocTree
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TocTree"]{1.0000, 1.0000, 0.8000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.5000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: tree, level, activeUrl. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Bundle size.** The component's code is 103.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 106.5 KB of code from outside its repository, mostly from tailwind-merge, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Tree"] --> c["TocTree"]
  c --> u0["Toc"]
```

**Components built on TocTree**

- [Toc](docs-toc.md)

## Similarity

```mermaid
quadrantChart
    title TocTree
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TocTree: [0.93, 0.50] radius: 8, color: #1a7f37
    Toc: [0.71, 0.44]
    RouterLink: [0.48, 0.76]
    Breadcrumb.CurrentPage: [0.45, 0.74]
    ColorView: [0.39, 0.65]
    Navigation: [0.37, 0.64]
    Side: [0.35, 0.53]
    ContributorsList: [0.34, 0.50]
    MenuLinkItem: [0.33, 0.88]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toc](docs-toc.md) | docs | Svelte | 60.7 | Both have a link that can mark the current item, show content and go somewhere, and have a link in a list item. | Only Toc has text. Not found in Toc: what it is for. |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both can appear only sometimes, and have a link that can mark the current item, show content and go somewhere. | This one is a list and RouterLink is a link. Only this one has a link in a list item and a list item in a list. Only RouterLink has a link that can be pressed, and has room for content in a link and room for content. |
| [Breadcrumb.CurrentPage](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-currentpage.md) | @spark-ui/components | React | 78.4 | Both have a link that can mark the current item, show content and go somewhere. | This one is a list and Breadcrumb.CurrentPage is a link. Only this one can appear only sometimes, and has a link in a list item and a list item in a list. Only Breadcrumb.CurrentPage has a link that can be disabled, and has room for content in a link. |
| [ColorView](../rhodist-pilot-spark-ios/sparkdemo-colorview.md) | SparkDemo | SwiftUI | 72.9 | Both are lists. Both can appear only sometimes, have a link that can go somewhere, and have a list. | Only this one has a link that can mark the current item and show content, and has a link in a list item. Only ColorView has a list in a link, a link in a list and a region in a list. |
| [Navigation](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-navigation.md) | ng-zorro-antd | Angular | 72.6 | Both are lists. Both can appear only sometimes, have a link that can go somewhere, and have a link in a list item and a list item in a list. | Only this one has a link that can mark the current item. Only Navigation has a link that can open somewhere else, has a list that can show content, and has text that can show content. |
| [Side](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-side.md) | ng-zorro-antd | Angular | 65.9 | Both are lists. Both can go somewhere and appear only sometimes, and have a list item in a list and a list. | Only this one has a link that can mark the current item. Only Side has text that can show content, and has a list in a list item. |
| [ContributorsList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-contributorslist.md) | ng-zorro-antd | Angular | 64.0 | Both are lists. Both have a link that can go somewhere, and have a list. | Only this one has a link that can mark the current item and show content, and has a link in a list item. Only ContributorsList has a link that can open somewhere else, and has a link in a list. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both can appear only sometimes, and have a link that can show content and go somewhere. | This one is a list and MenuLinkItem is a link. Only this one has a link that can mark the current item, and has a link in a list item and a list item in a list. |
