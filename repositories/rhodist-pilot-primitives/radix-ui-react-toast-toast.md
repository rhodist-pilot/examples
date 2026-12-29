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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: open, defaultOpen, onOpenChange, type, onEscapeKeyDown, onPause, onResume, onSwipeStart, onSwipeMove, onSwipeCancel, onSwipeEnd, \_\_scopeToast. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 12 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 29 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 797 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `toast.tsx:314`: Expected expression to be used

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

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
    NavigationMenuItem: [0.30, 0.42]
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
| [NavigationMenuItem](radix-ui-react-navigation-menu-navigationmenuitem.md) | @radix-ui/react-navigation-menu | React | 66.9 | Both are list items. Both can appear elsewhere on the page, and have a list item that can show content. | Only this one has a list item that can respond to keys, take focus and react to hover. |
| [Breadcrumb.Item](../rhodist-pilot-ant-design/antd-breadcrumb-item.md) | antd | React | 75.0 | Both are list items. Both can appear only sometimes, have a list item that can show content, and have text that can show content. | Only this one has a list item that can respond to keys, take focus and react to hover. Only Breadcrumb.Item has room for content in a list item and text in a list item. |
| [InternalBreadcrumbItem](../rhodist-pilot-ant-design/antd-internalbreadcrumbitem.md) | antd | React | 75.5 | Both are list items. Both can appear only sometimes, have a list item that can show content, and have text that can show content. | Only this one has a list item that can respond to keys, take focus and react to hover. Only InternalBreadcrumbItem has room for content in a list item and text in a list item. |
