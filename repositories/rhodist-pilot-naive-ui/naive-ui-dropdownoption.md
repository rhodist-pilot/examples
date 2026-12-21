---
name: DropdownOption
repository: rhodist-pilot/naive-ui
source: src/dropdown/src/DropdownOption.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 63.26
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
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

# DropdownOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownOption
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["DropdownOption"]{1.0000, 0.6833, 0.2143, 0.0000, 0.5000, 0.7845, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, tmNode, parentKey, placement, props, scrollable. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 96453 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14191 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 246.8 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'tmNode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: tmNode, parentKey, placement, props. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 386 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ChevronRightIcon"] --> c["DropdownOption"]
  p1["NDropdownMenu"] --> c
  p2["NIcon"] --> c
  p3["VBinder"] --> c
  p4["VFollower"] --> c
  p5["VTarget"] --> c
  c --> u0["DropdownMenu"]
```

**Components built on DropdownOption**

- [DropdownMenu](naive-ui-dropdownmenu.md)

## Similarity

```mermaid
quadrantChart
    title DropdownOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownOption: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMenu: [0.34, 0.60]
    SelectScrollDownButton: [0.28, 0.60]
    SelectScrollUpButton: [0.28, 0.60]
    BaseAnchor: [0.26, 0.55]
    InfiniteScroll: [0.26, 0.54]
    NotificationContainer: [0.26, 0.50]
    NScrollbar: [0.26, 0.49]
    Scrollbar: [0.26, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownMenu](naive-ui-dropdownmenu.md) | naive-ui | Vue | 69.2 | Both can scroll, react to hover, appear elsewhere on the page and be hidden. | Not found in either: what it is for. |
| [SelectScrollDownButton](../rhodist-pilot-primitives/radix-ui-react-select-selectscrolldownbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, appear elsewhere on the page, be hidden and be pressed. | Only this one can scroll, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in SelectScrollDownButton: what it is for and what it is made of. |
| [SelectScrollUpButton](../rhodist-pilot-primitives/radix-ui-react-select-selectscrollupbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, appear elsewhere on the page, be hidden and be pressed. | Only this one can scroll, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in SelectScrollUpButton: what it is for and what it is made of. |
| [BaseAnchor](naive-ui-baseanchor.md) | naive-ui | Vue | 66.3 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [InfiniteScroll](naive-ui-infinitescroll.md) | naive-ui | Vue | 65.9 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NotificationContainer](naive-ui-notificationcontainer.md) | naive-ui | Vue | 63.1 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NScrollbar](naive-ui-nscrollbar.md) | naive-ui | Vue | 62.7 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [Scrollbar](naive-ui-scrollbar.md) | naive-ui | Vue | 60.6 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
