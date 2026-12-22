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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tree, level, activeUrl. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Bundle size.** The raw bundle is 102966 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
