---
name: SelectMenu
repository: rhodist-pilot/naive-ui
source: src/_internal/select-menu/src/SelectMenu.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 57.88
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - simple functions
  - small files
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SelectMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SelectMenu"]{1.0000, 0.5771, 0.0714, 0.0000, 0.5000, 0.6595, 1.0000, 0.5747, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, scrollable, treeMate, multiple, size, value, autoPending, virtualScroll, show, labelField, valueField, loading, focusable, renderLabel, renderOption, nodeProps, showCheckmark, onMousedown, onScroll, onFocus, onBlur, onKeyup, onKeydown, onTabOut, onMouseenter, onMouseleave, onResize, resetMenuOnOptionsChange, inlineThemeDisabled, scrollbarProps, onToggle. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 99190 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 185.1 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15592 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'treeMate', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 31 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: treeMate, size, value, renderLabel, renderOption, nodeProps, onMousedown, onScroll, onFocus, onBlur, onKeyup, onKeydown, onTabOut, onMouseenter, onMouseleave, onResize, scrollbarProps, onToggle. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 35. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 626 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `SelectMenu.tsx:486`: `tabIndex` should only be declared on interactive elements.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NEmpty"] --> c["SelectMenu"]
  p1["NFocusDetector"] --> c
  p2["NInternalLoading"] --> c
  p3["NScrollbar"] --> c
  p4["NSelectGroupHeader"] --> c
  p5["NSelectOption"] --> c
  p6["VirtualList"] --> c
  c --> u0["AutoComplete"]
  c --> u1["CascaderSelectMenu"]
  c --> u2["Mention"]
  c --> u3["PopselectPanel"]
  c --> u4["Select"]
```

**Components built on SelectMenu**

- [AutoComplete](naive-ui-autocomplete.md)
- [CascaderSelectMenu](naive-ui-cascaderselectmenu.md)
- [Mention](naive-ui-mention.md)
- [PopselectPanel](naive-ui-popselectpanel.md)
- [Select](naive-ui-select.md)

## Similarity

```mermaid
quadrantChart
    title SelectMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    CascaderSelectMenu: [0.42, 0.69]
    PopselectPanel: [0.42, 0.61]
    Tabs: [0.41, 0.49]
    BodyWrapper: [0.39, 0.66]
    TabsButton: [0.38, 0.64]
    Modal: [0.38, 0.61]
    NModalEnvironment: [0.38, 0.57]
    NModalProvider: [0.38, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CascaderSelectMenu](naive-ui-cascaderselectmenu.md) | naive-ui | Vue | 69.3 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Not found in either: what it is for. |
| [PopselectPanel](naive-ui-popselectpanel.md) | naive-ui | Vue | 64.6 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Not found in either: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only Tabs can work in a form, and has a button that can be disabled. Not found in either: what it is for. |
| [BodyWrapper](naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only BodyWrapper can work in a form, and has a button that can be disabled. Not found in either: what it is for. |
| [TabsButton](naive-ui-tabsbutton.md) | naive-ui | Vue | 66.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll and react to hover. Only TabsButton can work in a form, and has a button that can be disabled. Not found in this one: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only Modal can work in a form and appear elsewhere on the page, and has a button that can be disabled. Not found in either: what it is for. |
| [NModalEnvironment](naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only NModalEnvironment can work in a form and appear elsewhere on the page, and has a button that can be disabled. Not found in either: what it is for. |
| [NModalProvider](naive-ui-nmodalprovider.md) | naive-ui | Vue | 57.2 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only NModalProvider can work in a form and appear elsewhere on the page, and has a button that can be disabled. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
