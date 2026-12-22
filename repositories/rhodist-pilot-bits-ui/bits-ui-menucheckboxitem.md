---
name: MenuCheckboxItem
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/menu/components/menu-checkbox-item.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 73.7
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# MenuCheckboxItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuCheckboxItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MenuCheckboxItem"]{1.0000, 1.0000, 0.7333, 0.2692, 0.0000, 0.7857, 0.9167, 1.0000, 0.6923, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: child, children, ref, id. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.2 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title MenuCheckboxItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuCheckboxItem · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuCheckboxItem · base-ui/react: [0.44, 0.67]
    Menu.CheckboxItem: [0.41, 0.64]
    ContextMenuCheckboxItem: [0.28, 0.45]
    DropdownMenuCheckboxItem: [0.28, 0.47]
    MenubarCheckboxItem: [0.28, 0.43]
    MenuCheckboxItem · radix-ui/react-menu: [0.28, 0.35]
    NzCascader: [0.22, 0.41]
    Monthrange: [0.17, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuCheckboxItem · @base-ui/react](../mui-base-ui/base-ui-react-menucheckboxitem.md) | @base-ui/react | React | 83.9 | Both are menu checkboxes. Both have a menu checkbox that can be on or off, be pressed and show content. | Only this one has a menu checkbox that can be disabled, react to focus and take focus. |
| [Menu.CheckboxItem](../rhodist-pilot-spark-web/spark-ui-components-menu-checkboxitem.md) | @spark-ui/components | React | 82.2 | Both are menu checkboxes. Both have a menu checkbox that can be on or off, be pressed and show content. | Only this one has a menu checkbox that can be disabled, react to focus and take focus. Only Menu.CheckboxItem has text that can be hidden and show content. |
| [ContextMenuCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenucheckboxitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu checkboxes. Both can react to focus, react to hover and respond to keys, and have a menu checkbox that can show content. | Only this one has a menu checkbox that can be disabled, react to focus and take focus. Only ContextMenuCheckboxItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [DropdownMenuCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenucheckboxitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu checkboxes. Both can react to focus, react to hover and respond to keys, and have a menu checkbox that can show content. | Only this one has a menu checkbox that can be disabled, react to focus and take focus. Only DropdownMenuCheckboxItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenubarCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarcheckboxitem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu checkboxes. Both can react to focus, react to hover and respond to keys, and have a menu checkbox that can show content. | Only this one has a menu checkbox that can be disabled, react to focus and take focus. Only MenubarCheckboxItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenuCheckboxItem · @radix-ui/react-menu](../rhodist-pilot-primitives/radix-ui-react-menu-menucheckboxitem.md) | @radix-ui/react-menu | React | 64.5 | Both are menu checkboxes. Both can react to focus, react to hover and respond to keys, and have a menu checkbox that can show content. | Only this one has a menu checkbox that can be disabled, react to focus and take focus. Only MenuCheckboxItem · @radix-ui/react-menu has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [NzCascader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both are menu checkboxes. Both can react to hover, be disabled, take focus and be pressed. | Only this one has a menu checkbox that can be disabled, react to focus and respond to keys. Only NzCascader has a list item that can react to hover and be pressed, and has a text field that can suggest entries. |
| [Monthrange](../rhodist-pilot-naive-ui/naive-ui-monthrange.md) | naive-ui | Vue | 58.9 | Both can react to focus, react to hover, respond to keys and take focus. | Only this one has a menu checkbox that can be disabled and be on or off. Only Monthrange can scroll and be hidden. Not found in Monthrange: what it is for. |
