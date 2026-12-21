---
name: Monthrange
repository: rhodist-pilot/naive-ui
source: src/date-picker/src/panel/monthrange.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 58.88
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input documentation
  - required input defaults
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Monthrange

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Monthrange
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Monthrange"]{1.0000, 0.5000, 0.2143, 0.0000, 0.5000, 0.8720, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'type', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: type. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: type. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 151859 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20963 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 388.4 KB of code from outside its repository, most of it from date-fns, lodash-es, vueuc. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 341 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `monthrange.tsx:113`: `tabIndex` should only be declared on interactive elements.

### Impact

```mermaid
flowchart LR
  p0["NBaseFocusDetector"] --> c["Monthrange"]
  p1["NScrollbar"] --> c
  p2["NxButton"] --> c
  p3["VirtualList"] --> c
  c --> u0["DatePicker"]
```

**Components built on Monthrange**

- [DatePicker](naive-ui-datepicker.md)

## Similarity

```mermaid
quadrantChart
    title Monthrange
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Monthrange: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItem: [0.23, 0.73]
    NzRate: [0.22, 0.67]
    Rate: [0.22, 0.74]
    Month: [0.22, 0.64]
    Panel: [0.22, 0.55]
    ContextMenuCheckboxItem: [0.22, 0.70]
    ContextMenuItem: [0.22, 0.70]
    ContextMenuRadioItem: [0.22, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuItem](../rhodist-pilot-bits-ui/bits-ui-menuitem.md) | bits-ui | Svelte | 72.6 | Both can react to focus, react to hover, respond to keys and take focus. | Only this one can scroll and be hidden. Only MenuItem has a menu item that can be disabled. Not found in this one: what it is for. |
| [NzRate](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzrate.md) | ng-zorro-antd | Angular | 69.1 | Both can react to focus, react to hover, respond to keys and take focus. | Only this one can scroll, be hidden and be pressed. Not found in this one: what it is for. |
| [Rate](../react-component-rate/rc-component-rate-rate.md) | @rc-component/rate | React | 73.3 | Both can react to focus, react to hover, respond to keys and take focus. | Only this one can scroll and be hidden. Only Rate has a radio button that can be on or off. Not found in this one: what it is for. |
| [Month](naive-ui-month.md) | naive-ui | Vue | 67.3 | Both can scroll, react to focus, react to hover and respond to keys. | Only Month can work in a form, has a button that can be disabled, and has an image that can carry a label. Not found in either: what it is for. |
| [Panel](naive-ui-panel.md) | naive-ui | Vue | 61.7 | Both can scroll, react to focus, react to hover and respond to keys. | Only Panel can work in a form, has a button that can be disabled, and has an image that can carry a label. Not found in either: what it is for. |
| [ContextMenuCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenucheckboxitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, react to hover, respond to keys and take focus. | Only this one can scroll and be hidden. Only ContextMenuCheckboxItem has a menu item that can be disabled. Not found in this one: what it is for. |
| [ContextMenuItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, react to hover, respond to keys and take focus. | Only this one can scroll and be hidden. Only ContextMenuItem has a menu item that can be disabled. Not found in this one: what it is for. |
| [ContextMenuRadioItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradioitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, react to hover, respond to keys and take focus. | Only this one can scroll and be hidden. Only ContextMenuRadioItem has a menu item that can be disabled. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
