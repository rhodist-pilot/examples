---
name: RovingFocusGroupItem
repository: rhodist-pilot/primitives
source: packages/react/roving-focus/src/roving-focus-group.tsx
framework: React
written or installed: written
owner: none
score: 65.67
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RovingFocusGroupItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RovingFocusGroupItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RovingFocusGroupItem"]{1.0000, 0.9286, 0.0714, 0.0000, 0.5000, 0.8481, 1.0000, 1.0000, 0.6000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tabStopId, focusable, active, children, \_\_scopeRovingFocusGroup. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 11 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 307 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.span"] --> c["RovingFocusGroupItem"]
  c --> u0["MenubarTrigger"]
  c --> u1["MenuItem"]
  c --> u2["MenuSubTrigger"]
  c --> u3["OneTimePasswordFieldInput"]
  c --> u4["RadioGroupItemTrigger"]
  c --> u5["TabsTrigger"]
  c --> u6["ToggleGroupItem"]
  c --> u7["ToolbarButton"]
  c --> u8["ToolbarLink"]
```

**Components built on RovingFocusGroupItem**

- [MenubarTrigger](radix-ui-react-menubar-menubartrigger.md)
- [MenuItem](radix-ui-react-menu-menuitem.md)
- [MenuSubTrigger](radix-ui-react-menu-menusubtrigger.md)
- [OneTimePasswordFieldInput](radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md)
- [RadioGroupItemTrigger](radix-ui-react-radio-group-radiogroupitemtrigger.md)
- [TabsTrigger](radix-ui-react-tabs-tabstrigger.md)
- [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md)
- [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md)
- [ToolbarLink](radix-ui-react-toolbar-toolbarlink.md)

## Similarity

```mermaid
quadrantChart
    title RovingFocusGroupItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RovingFocusGroupItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ToolbarButton: [0.55, 0.66]
    SliderThumb: [0.44, 0.52]
    ToggleGroupItem: [0.43, 0.68]
    ToolbarToggleItem: [0.43, 0.61]
    ToolbarLink: [0.42, 0.66]
    CollapsePanel: [0.41, 0.58]
    ComboboxPopup: [0.38, 0.56]
    ContextMenuItem: [0.34, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 75.5 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ToolbarButton has a button that can show content and be pressed, and has a button in text. Not found in this one: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, and have text that can respond to keys, take focus and show content. | Only this one has text that can react to focus and be pressed. Only SliderThumb has room for content. Not found in either: what it is for. |
| [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md) | @radix-ui/react-toggle-group | React | 76.3 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ToggleGroupItem has a button that can stay pressed, show content and be pressed. Not found in either: what it is for. |
| [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) | @radix-ui/react-toolbar | React | 72.4 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ToolbarToggleItem has a button that can stay pressed, show content and be pressed. Not found in this one: what it is for. |
| [ToolbarLink](radix-ui-react-toolbar-toolbarlink.md) | @radix-ui/react-toolbar | React | 75.5 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ToolbarLink has a link that can respond to keys, show content and go somewhere. Not found in this one: what it is for. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has text that can react to focus. Only CollapsePanel has room for content. Not found in either: what it is for. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 69.2 | Both can react to focus, and have text that can take focus, be pressed and show content. | Only this one has text that can respond to keys, and has room for content in text. Only ComboboxPopup has text that can carry a label. Not found in either: what it is for. |
| [ContextMenuItem](radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ContextMenuItem has a menu item that can react to focus, react to hover and show content. Not found in this one: what it is for. |
