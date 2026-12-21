---
name: NavigationMenuLink
repository: rhodist-pilot/primitives
source: packages/react/navigation-menu/src/navigation-menu.tsx
framework: React
written or installed: written
owner: none
score: 74.25
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NavigationMenuLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationMenuLink"]{1.0000, 1.0000, 0.8333, 0.0714, 0.7692, 0.5000, 0.6333, 1.0000, 0.6667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: active, onSelect, \_\_scopeNavigationMenu. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 34892 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **File size.** The component is 1118 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 26. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `navigation-menu.tsx:771`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FocusGroupItem"] --> c["NavigationMenuLink"]
  p1["Primitive.a"] --> c
  p2["Primitive.button"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuLink · radix-ui/react-navigation-menu: [0.93, 0.50] radius: 8, color: #1a7f37
    RouterLink: [0.43, 0.59]
    Breadcrumb.CurrentPage: [0.32, 0.57]
    App: [0.32, 0.14]
    TocTree: [0.31, 0.33]
    Toc: [0.31, 0.27]
    NavigationMenuLink · bits-ui: [0.31, 0.46]
    MobileLink: [0.30, 0.42]
    NzFloatButton: [0.30, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both have a link that can mark the current item, be pressed, show content and go somewhere. | Only this one can appear elsewhere on the page, and has a button that can respond to keys and show content. Only RouterLink can appear only sometimes, and has room for content in a link and room for content. Not found in this one: what it is for. |
| [Breadcrumb.CurrentPage](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-currentpage.md) | @spark-ui/components | React | 78.4 | Both have a link that can mark the current item, show content and go somewhere. | Only this one has a link that can be pressed, and has a button that can respond to keys and show content. Only Breadcrumb.CurrentPage has a link that can be disabled, and has room for content in a link. Not found in this one: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, have a link that can be pressed and go somewhere, and have a button that can be pressed. | Only this one has a link that can mark the current item and show content, and has a button that can respond to keys. Only App can appear only sometimes, has a button that can react to focus, and has text. Not found in either: what it is for. |
| [TocTree](../rhodist-pilot-bits-ui/docs-toctree.md) | docs | Svelte | 64.1 | Both have a link that can mark the current item, show content and go somewhere. | Only this one has a link that can be pressed, and has a button that can respond to keys and show content. Only TocTree can appear only sometimes, and has a link in a list item and a list item in a list. Not found in this one: what it is for. |
| [Toc](../rhodist-pilot-bits-ui/docs-toc.md) | docs | Svelte | 60.7 | Both have a link that can mark the current item, show content and go somewhere. | Only this one has a link that can be pressed, and has a button that can respond to keys and show content. Only Toc can appear only sometimes, and has a link in a list item and a list item in a list. Not found in either: what it is for. |
| [NavigationMenuLink · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both have a link that can mark the current item, be pressed, show content and go somewhere. | Only this one can appear elsewhere on the page, and has a button that can respond to keys and show content. Only NavigationMenuLink · bits-ui has a link that can react to focus, respond to keys and react to hover. Not found in this one: what it is for. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both have a link that can be pressed, show content and go somewhere. | Only this one has a link that can mark the current item, and has a button that can respond to keys and show content. Only MobileLink has room for content in a link. Not found in this one: what it is for. |
| [NzFloatButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can be pressed, show content and go somewhere, and have a button that can show content. | Only this one can appear elsewhere on the page, has a link that can mark the current item, and has a button that can respond to keys. Only NzFloatButton can carry a label, has a link that can open somewhere else, and has text that can show content. Not found in either: what it is for. |
