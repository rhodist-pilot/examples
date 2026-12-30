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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: tabStopId, focusable, active, children, \_\_scopeRovingFocusGroup. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 11 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 307 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    ToolbarButton: [0.55, 0.68]
    SliderThumb: [0.44, 0.52]
    ToggleGroupItem: [0.43, 0.68]
    ToolbarToggleItem: [0.43, 0.61]
    ToolbarLink: [0.42, 0.68]
    CollapsePanel: [0.41, 0.58]
    ComboboxPopup: [0.38, 0.57]
    ContextMenuItem: [0.34, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 76.3 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ToolbarButton has a button that can show content and be pressed, and has a button in text. Not found in this one: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, and have text that can respond to keys, take focus and show content. | Only this one has text that can react to focus and be pressed. Only SliderThumb has room for content. Not found in either: what it is for. |
| [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md) | @radix-ui/react-toggle-group | React | 76.3 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ToggleGroupItem has a button that can stay pressed, show content and be pressed. Not found in either: what it is for. |
| [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) | @radix-ui/react-toolbar | React | 72.4 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ToolbarToggleItem has a button that can stay pressed, show content and be pressed. Not found in this one: what it is for. |
| [ToolbarLink](radix-ui-react-toolbar-toolbarlink.md) | @radix-ui/react-toolbar | React | 76.3 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ToolbarLink has a link that can respond to keys, show content and go somewhere. Not found in this one: what it is for. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has text that can react to focus. Only CollapsePanel has room for content. Not found in either: what it is for. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 70.2 | Both can react to focus, and have text that can take focus, be pressed and show content. | Only this one has text that can respond to keys, and has room for content in text. Only ComboboxPopup has text that can carry a label. Not found in either: what it is for. |
| [ContextMenuItem](radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has room for content in text. Only ContextMenuItem has a menu item that can react to focus, react to hover and show content. Not found in this one: what it is for. |
