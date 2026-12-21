---
name: NavigationMenuList
repository: rhodist-pilot/primitives
source: packages/react/navigation-menu/src/navigation-menu.tsx
framework: React
written or installed: written
owner: none
score: 66.01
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

# NavigationMenuList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NavigationMenuList"]{1.0000, 0.8000, 0.0714, 0.7000, 0.5000, 0.6333, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeNavigationMenu. _Effort: small._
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

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FocusGroup"] --> c["NavigationMenuList"]
  p1["Primitive.div"] --> c
  p2["Primitive.ul"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuList · radix-ui/react-navigation-menu: [0.93, 0.50] radius: 8, color: #1a7f37
    List: [0.43, 0.59]
    NavigationMenuList · bits-ui: [0.42, 0.47]
    Legend: [0.42, 0.63]
    NzTimeline: [0.41, 0.54]
    Dropdown.Items: [0.37, 0.68]
    Ol · docs: [0.37, 0.32]
    Ol · naive-ui: [0.37, 0.62]
    Ul: [0.37, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [List](../rhodist-pilot-naive-ui/naive-ui-list.md) | naive-ui | Vue | 71.4 | Both can appear only sometimes, and have a list that can show content. | Only this one can appear elsewhere on the page. Only List has room for content in a list. Not found in this one: what it is for. |
| [NavigationMenuList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both can appear only sometimes, and have a list that can show content. | Only this one can appear elsewhere on the page. Only NavigationMenuList · bits-ui has room for content in a list and room for content. Not found in this one: what it is for. |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both have a list that can show content. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in this one: what it is for. |
| [NzTimeline](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both can appear only sometimes, and have a list that can show content. | Only this one can appear elsewhere on the page. Only NzTimeline has a list item in a list and room for content. Not found in this one: what it is for. |
| [Dropdown.Items](../rhodist-pilot-spark-web/spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both have a list that can show content. | Only this one can appear elsewhere on the page and appear only sometimes. Only Dropdown.Items has room for content in a list. Not found in this one: what it is for. |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both have a list that can show content. | Only this one can appear elsewhere on the page and appear only sometimes. Only Ol · docs has room for content in a list. Not found in this one: what it is for. |
| [Ol · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both have a list that can show content. | Only this one can appear elsewhere on the page and appear only sometimes. Only Ol · naive-ui has room for content in a list. Not found in this one: what it is for. |
| [Ul](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both have a list that can show content. | Only this one can appear elsewhere on the page and appear only sometimes. Only Ul has room for content in a list. Not found in this one: what it is for. |
