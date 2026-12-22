---
name: Menu.Item
repository: rhodist-pilot/ant-design
source: components/menu/MenuItem.tsx
framework: React
written or installed: written
owner: none
score: 74.8
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - usage examples
  - usage guidance
very similar components:
  - MenuItem
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Menu.Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu.Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Menu.Item"]{1.0000, 0.5556, 0.2143, 0.9200, 0.5000, 0.7500, 1.0000, 1.0000, 0.1667, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, danger, title, className, children, extra. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 126133 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19829 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 551.6 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @rc-component/menu. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: icon (slot), title (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `MenuItem.tsx:59`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Item"] --> c["Menu.Item"]
  p1["Tooltip"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Menu.Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItem: [0.80, 0.55]
    Toast · radix-ui/react-toast: [0.49, 0.44]
    NzPaginationItem: [0.35, 0.55]
    Breadcrumb.Item: [0.32, 0.50]
    InternalBreadcrumbItem: [0.32, 0.51]
    DateRangePopup: [0.31, 0.49]
    Toast · svelte-sonner: [0.30, 0.41]
    NavigationMenuItem: [0.29, 0.40]
```

The most similar is MenuItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) | @rc-component/menu | React | 78.0 | Both are list items. Both have a list item that can react to focus, respond to keys, take focus and be disabled. | Only this one has text that can show content, and has room for content in text. |
| [Toast · @radix-ui/react-toast](../rhodist-pilot-primitives/radix-ui-react-toast-toast.md) | @radix-ui/react-toast | React | 71.5 | Both are list items. Both have a list item that can respond to keys, take focus, be pressed and show content. | Only this one has a list item that can react to focus and be disabled, and has room for content in text. Only Toast · @radix-ui/react-toast can appear elsewhere on the page, has a list item that can react to hover, and has a status that can show content. |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both can be disabled, and have a list item that can be pressed and show content. | Only this one has a list item that can react to focus, respond to keys and take focus. Only NzPaginationItem has a list item that can carry a label, and has a button that can carry a label and be disabled. |
| [Breadcrumb.Item](antd-breadcrumb-item.md) | antd | React | 75.0 | Both are list items. Both can appear only sometimes, have a list item that can show content, and have text that can show content. | Only this one has a list item that can react to focus, respond to keys and take focus. Only Breadcrumb.Item has room for content in a list item and text in a list item. |
| [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) | antd | React | 75.5 | Both are list items. Both can appear only sometimes, have a list item that can show content, and have text that can show content. | Only this one has a list item that can react to focus, respond to keys and take focus. Only InternalBreadcrumbItem has room for content in a list item and text in a list item. |
| [DateRangePopup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both are list items. Both can be disabled and take focus, have a list item that can be pressed, and have text that can show content. | Only this one has a list item that can react to focus, respond to keys and be disabled. Only DateRangePopup has a list item that can react to hover, has a list that can show content, and has a button that can carry a label. |
| [Toast · svelte-sonner](../wobsoriano-svelte-sonner/svelte-sonner-toast.md) | svelte-sonner | Svelte | 69.7 | Both are list items. Both can appear only sometimes, and have a list item that can take focus and be pressed. | Only this one has a list item that can react to focus, respond to keys and be disabled. Only Toast · svelte-sonner has a list item that can announce changes, take drag and drop and react to hover. |
| [NavigationMenuItem](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both can appear only sometimes, have a list item that can show content, and have room for content. | Only this one has a list item that can react to focus, respond to keys and take focus. Only NavigationMenuItem has room for content in a list item. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
