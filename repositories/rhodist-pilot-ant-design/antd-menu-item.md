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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: icon, danger, title, className, children, extra. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 126.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 551.6 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @rc-component/menu. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot), title (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `MenuItem.tsx:59`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
