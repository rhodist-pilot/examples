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
rhodist version: source-104857db1256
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

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: type. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: type. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: type. Add a type to each one. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 151.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 21.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 388.4 KB of code from outside its repository, mostly from date-fns, lodash-es, vueuc. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 341 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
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
