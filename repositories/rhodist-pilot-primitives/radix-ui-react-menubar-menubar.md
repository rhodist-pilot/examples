---
name: Menubar
repository: rhodist-pilot/primitives
source: packages/react/menubar/src/menubar.tsx
framework: React
written or installed: written
owner: none
score: 77.06
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Menubar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menubar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Menubar"]{1.0000, 1.0000, 0.8857, 0.0714, 0.7692, 0.5000, 0.8681, 1.0000, 0.3333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, defaultValue, onValueChange, loop, dir, \_\_scopeMenubar. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **File size.** The component is 550 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `menubar.tsx:382`: Using a spread operator here creates a new object unnecessarily.
  - `menubar.tsx:639`: Using a spread operator here creates a new object unnecessarily.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["Menubar"]
  p1["RovingFocusGroup.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Menubar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menubar · radix-ui/react-menubar: [0.93, 0.50] radius: 8, color: #1a7f37
    Menubar · bits-ui: [0.43, 0.41]
    RovingFocusGroup: [0.22, 0.14]
    ToggleGroup: [0.21, 0.48]
    ToolbarToggleGroup: [0.21, 0.42]
    ComboboxPopup: [0.19, 0.37]
    FilterDropdownList: [0.18, 0.34]
    MenuFilterList: [0.18, 0.55]
    ContextMenuContent: [0.17, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menubar · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menubar.md) | bits-ui | Svelte | 71.4 | Both are menu bars. Both have a menu bar that can show content. | Only this one can react to focus, take focus and be pressed. Only Menubar · bits-ui can appear only sometimes, and has room for content in a menu bar. |
| [RovingFocusGroup](radix-ui-react-roving-focus-rovingfocusgroup.md) | @radix-ui/react-roving-focus | React | 55.2 | Both can react to focus, take focus, be pressed and show content. | Not found in RovingFocusGroup: what it is for. |
| [ToggleGroup](radix-ui-react-toggle-group-togglegroup.md) | @radix-ui/react-toggle-group | React | 76.0 | Both can react to focus, take focus, be pressed and show content. | This one is a menu bar and ToggleGroup is a toolbar. Only ToggleGroup can appear only sometimes. |
| [ToolbarToggleGroup](radix-ui-react-toolbar-toolbartogglegroup.md) | @radix-ui/react-toolbar | React | 72.4 | Both can react to focus, take focus, be pressed and show content. | This one is a menu bar and ToolbarToggleGroup is a toolbar. Only ToolbarToggleGroup can appear only sometimes. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 69.2 | Both can react to focus, take focus, be pressed and show content. | Only ComboboxPopup can appear only sometimes, and has text that can carry a label. Not found in ComboboxPopup: what it is for. |
| [FilterDropdownList](../mui-base-ui/base-ui-react-filterdropdownlist.md) | @base-ui/react | React | 67.5 | Both can react to focus, take focus, be pressed and show content. | Only FilterDropdownList can react to hover. Not found in FilterDropdownList: what it is for. |
| [MenuFilterList](../mui-base-ui/base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both can react to focus, take focus, be pressed and show content. | This one is a menu bar and MenuFilterList is a menu. Only MenuFilterList can react to hover. |
| [ContextMenuContent](radix-ui-react-context-menu-contextmenucontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, take focus, be pressed and show content. | Only ContextMenuContent can respond to keys and appear only sometimes. Not found in ContextMenuContent: what it is for. |
