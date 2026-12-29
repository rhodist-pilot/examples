---
name: Menubar
repository: rhodist-pilot/primitives
source: packages/react/menubar/src/menubar.tsx
framework: React
written or installed: written
owner: none
score: 78.4
findings:
  - component description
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
rhodist version: source-104857db1256
---

# Menubar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menubar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Menubar"]{1.0000, 1.0000, 0.8857, 0.0714, 0.7692, 0.5000, 0.8681, 1.0000, 0.3333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, defaultValue, onValueChange, loop, dir, \_\_scopeMenubar. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **File size.** The component is 550 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `menubar.tsx:382`: Using a spread operator here creates a new object unnecessarily.
  - `menubar.tsx:639`: Using a spread operator here creates a new object unnecessarily.

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    Menubar · bits-ui: [0.43, 0.38]
    RovingFocusGroup: [0.22, 0.11]
    ToggleGroup: [0.21, 0.46]
    ToolbarToggleGroup: [0.21, 0.40]
    ComboboxPopup: [0.19, 0.36]
    FilterDropdownList: [0.18, 0.34]
    MenuFilterList: [0.18, 0.53]
    ContextMenuContent: [0.17, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menubar · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menubar.md) | bits-ui | Svelte | 71.4 | Both are menu bars. Both have a menu bar that can show content. | Only this one can react to focus, take focus and be pressed. Only Menubar · bits-ui can appear only sometimes, and has room for content in a menu bar. |
| [RovingFocusGroup](radix-ui-react-roving-focus-rovingfocusgroup.md) | @radix-ui/react-roving-focus | React | 55.2 | Both can react to focus, take focus, be pressed and show content. | Not found in RovingFocusGroup: what it is for. |
| [ToggleGroup](radix-ui-react-toggle-group-togglegroup.md) | @radix-ui/react-toggle-group | React | 76.0 | Both can react to focus, take focus, be pressed and show content. | This one is a menu bar and ToggleGroup is a toolbar. Only ToggleGroup can appear only sometimes. |
| [ToolbarToggleGroup](radix-ui-react-toolbar-toolbartogglegroup.md) | @radix-ui/react-toolbar | React | 72.4 | Both can react to focus, take focus, be pressed and show content. | This one is a menu bar and ToolbarToggleGroup is a toolbar. Only ToolbarToggleGroup can appear only sometimes. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 70.2 | Both can react to focus, take focus, be pressed and show content. | Only ComboboxPopup can appear only sometimes, and has text that can carry a label. Not found in ComboboxPopup: what it is for. |
| [FilterDropdownList](../mui-base-ui/base-ui-react-filterdropdownlist.md) | @base-ui/react | React | 68.6 | Both can react to focus, take focus, be pressed and show content. | Only FilterDropdownList can react to hover. Not found in FilterDropdownList: what it is for. |
| [MenuFilterList](../mui-base-ui/base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both can react to focus, take focus, be pressed and show content. | This one is a menu bar and MenuFilterList is a menu. Only MenuFilterList can react to hover. |
| [ContextMenuContent](radix-ui-react-context-menu-contextmenucontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, take focus, be pressed and show content. | Only ContextMenuContent can respond to keys and appear only sometimes. Not found in ContextMenuContent: what it is for. |
