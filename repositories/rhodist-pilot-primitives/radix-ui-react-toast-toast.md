---
name: Toast
repository: rhodist-pilot/primitives
source: packages/react/toast/src/toast.tsx
framework: React
written or installed: written
owner: none
score: 71.49
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - few inputs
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
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Toast

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toast"]{1.0000, 1.0000, 0.8250, 0.1123, 0.5385, 0.5000, 0.6245, 1.0000, 1.0000, 0.4286, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open, defaultOpen, onOpenChange, type, onEscapeKeyDown, onPause, onResume, onSwipeStart, onSwipeMove, onSwipeCancel, onSwipeEnd, \_\_scopeToast. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 12 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 29. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 797 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `toast.tsx:314`: Expected expression to be used

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["DismissableLayer.Root"] --> c["Toast"]
  p1["Portal"] --> c
  p2["Presence"] --> c
  p3["Primitive.li"] --> c
  p4["ToastAnnounce"] --> c
  p5["ToastImpl"] --> c
  p6["VisuallyHidden"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Toast
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toast · radix-ui/react-toast: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.Item: [0.49, 0.56]
    MenuItem: [0.47, 0.61]
    DateRangePopup: [0.39, 0.55]
    Toast · svelte-sonner: [0.37, 0.47]
    NzPaginationItem: [0.31, 0.60]
    NavigationMenuItem: [0.30, 0.41]
    Breadcrumb.Item: [0.29, 0.56]
    InternalBreadcrumbItem: [0.29, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menu.Item](../rhodist-pilot-ant-design/antd-menu-item.md) | antd | React | 74.8 | Both are list items. Both have a list item that can respond to keys, take focus, be pressed and show content. | Only this one can appear elsewhere on the page, has a list item that can react to hover, and has a status that can show content. Only Menu.Item has a list item that can react to focus and be disabled, and has room for content in text. |
| [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) | @rc-component/menu | React | 78.0 | Both are list items. Both have a list item that can respond to keys, take focus, be pressed and show content. | Only this one can appear elsewhere on the page, has a list item that can react to hover, and has a status that can show content. Only MenuItem has a list item that can react to focus and be disabled. |
| [DateRangePopup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both are list items. Both can take focus, have a list item that can react to hover and be pressed, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list item that can respond to keys. Only DateRangePopup has a list that can show content, and has a button that can carry a label and be disabled. |
| [Toast · svelte-sonner](../wobsoriano-svelte-sonner/svelte-sonner-toast.md) | svelte-sonner | Svelte | 69.7 | Both are list items. Both have a list item that can take focus, react to hover and be pressed. | Only this one has a list item that can respond to keys and show content, and has a status that can show content. Only Toast · svelte-sonner has a list item that can announce changes and take drag and drop, and has a button that can carry a label. |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both can appear only sometimes, and have a list item that can be pressed and show content. | Only this one has a list item that can respond to keys, take focus and react to hover. Only NzPaginationItem has a list item that can carry a label, and has a button that can carry a label and be disabled. |
| [NavigationMenuItem](radix-ui-react-navigation-menu-navigationmenuitem.md) | @radix-ui/react-navigation-menu | React | 66.0 | Both are list items. Both can appear elsewhere on the page, and have a list item that can show content. | Only this one has a list item that can respond to keys, take focus and react to hover. |
| [Breadcrumb.Item](../rhodist-pilot-ant-design/antd-breadcrumb-item.md) | antd | React | 75.0 | Both are list items. Both can appear only sometimes, have a list item that can show content, and have text that can show content. | Only this one has a list item that can respond to keys, take focus and react to hover. Only Breadcrumb.Item has room for content in a list item and text in a list item. |
| [InternalBreadcrumbItem](../rhodist-pilot-ant-design/antd-internalbreadcrumbitem.md) | antd | React | 75.5 | Both are list items. Both can appear only sometimes, have a list item that can show content, and have text that can show content. | Only this one has a list item that can respond to keys, take focus and react to hover. Only InternalBreadcrumbItem has room for content in a list item and text in a list item. |
