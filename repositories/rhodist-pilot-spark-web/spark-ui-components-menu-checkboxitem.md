---
name: Menu.CheckboxItem
repository: rhodist-pilot/spark-web
source: packages/components/src/menu/MenuCheckboxItem.tsx
framework: React
written or installed: written
owner: none
score: 82.17
findings:
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Menu.CheckboxItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu.CheckboxItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Menu.CheckboxItem"]{1.0000, 0.8889, 0.8125, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, children, className. _Effort: small._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseMenu.CheckboxItem"] --> c["Menu.CheckboxItem"]
  p1["BaseMenu.CheckboxItemIndicator"] --> c
  p2["Check"] --> c
  p3["Icon"] --> c
  c --> u0["A11yMenu"]
```

**Components built on Menu.CheckboxItem**

- [A11yMenu](spark-a11ymenu.md)

## Similarity

```mermaid
quadrantChart
    title Menu.CheckboxItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu.CheckboxItem: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuCheckboxItem · base-ui/react: [0.69, 0.53]
    MenuCheckboxItem · bits-ui: [0.41, 0.36]
    ContextMenuCheckboxItem: [0.26, 0.31]
    DropdownMenuCheckboxItem: [0.26, 0.33]
    MenubarCheckboxItem: [0.26, 0.29]
    MenuCheckboxItem · radix-ui/react-menu: [0.26, 0.21]
    SwitchUIView: [0.22, 0.17]
    ProgressTracker.StepIndicator: [0.22, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuCheckboxItem · @base-ui/react](../mui-base-ui/base-ui-react-menucheckboxitem.md) | @base-ui/react | React | 83.9 | Both are menu checkboxes. Both have a menu checkbox that can be on or off, be pressed and show content. | Only this one has text that can be hidden and show content. |
| [MenuCheckboxItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menucheckboxitem.md) | bits-ui | Svelte | 73.7 | Both are menu checkboxes. Both have a menu checkbox that can be on or off, be pressed and show content. | Only this one has text that can be hidden and show content. Only MenuCheckboxItem · bits-ui has a menu checkbox that can be disabled, react to focus and take focus. |
| [ContextMenuCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenucheckboxitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu checkboxes. Both can be pressed and appear only sometimes, have a menu checkbox that can show content, and have text that can show content. | Only this one has a menu checkbox that can be on or off and be pressed, and has text that can be hidden. Only ContextMenuCheckboxItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [DropdownMenuCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenucheckboxitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu checkboxes. Both can be pressed and appear only sometimes, have a menu checkbox that can show content, and have text that can show content. | Only this one has a menu checkbox that can be on or off and be pressed, and has text that can be hidden. Only DropdownMenuCheckboxItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenubarCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarcheckboxitem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu checkboxes. Both can be pressed and appear only sometimes, have a menu checkbox that can show content, and have text that can show content. | Only this one has a menu checkbox that can be on or off and be pressed, and has text that can be hidden. Only MenubarCheckboxItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenuCheckboxItem · @radix-ui/react-menu](../rhodist-pilot-primitives/radix-ui-react-menu-menucheckboxitem.md) | @radix-ui/react-menu | React | 64.5 | Both are menu checkboxes. Both can be pressed and appear only sometimes, have a menu checkbox that can show content, and have text that can show content. | Only this one has a menu checkbox that can be on or off and be pressed, and has text that can be hidden. Only MenuCheckboxItem · @radix-ui/react-menu has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [SwitchUIView](../rhodist-pilot-spark-ios/spark-switchuiview.md) | Spark | UIKit | 62.2 | Both can be pressed, and have text that can be hidden and show content. | Only this one can appear only sometimes, and has a menu checkbox that can be on or off and show content. Only SwitchUIView can take drag and drop and describe its value in words, and has an image that can show an image or media. Not found in SwitchUIView: what it is for. |
| [ProgressTracker.StepIndicator](spark-ui-components-progresstracker-stepindicator.md) | @spark-ui/components | React | 76.9 | Both can appear only sometimes, have text that can be hidden and show content, and have an icon that can show content. | Only this one has a menu checkbox that can be on or off, be pressed and show content. Not found in ProgressTracker.StepIndicator: what it is for and what it is made of. |
