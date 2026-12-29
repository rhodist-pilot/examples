---
name: MenuCheckboxItem
repository: mui/base-ui
source: menu/checkbox-item/MenuCheckboxItem.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.88
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuCheckboxItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuCheckboxItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuCheckboxItem"]{1.0000, 1.0000, 0.8500, 0.5238, 0.8572, 0.9167, 1.0000, 0.1667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 35.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `MenuCheckboxItem.mjs:19`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuCheckboxItem.mjs:20`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuCheckboxItem.mjs:28`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["MenuCheckboxItemContext.Provider"] --> c["MenuCheckboxItem"]
  p1["MenuCheckboxItemPlain"] --> c
  c --> u0["Menu.CheckboxItem"]
```

**Components built on MenuCheckboxItem**

- [Menu.CheckboxItem](../rhodist-pilot-spark-web/spark-ui-components-menu-checkboxitem.md)

## Similarity

```mermaid
quadrantChart
    title MenuCheckboxItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuCheckboxItem · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.CheckboxItem: [0.69, 0.47]
    MenuCheckboxItem · bits-ui: [0.44, 0.33]
    ContextMenuCheckboxItem: [0.22, 0.28]
    DropdownMenuCheckboxItem: [0.22, 0.30]
    MenubarCheckboxItem: [0.22, 0.26]
    MenuCheckboxItem · radix-ui/react-menu: [0.22, 0.18]
    NzCascader: [0.18, 0.24]
    A11yMenu: [0.11, 0.10]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menu.CheckboxItem](../rhodist-pilot-spark-web/spark-ui-components-menu-checkboxitem.md) | @spark-ui/components | React | 82.2 | Both are menu checkboxes. Both have a menu checkbox that can be on or off, be pressed and show content. | Only Menu.CheckboxItem has text that can be hidden and show content. |
| [MenuCheckboxItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menucheckboxitem.md) | bits-ui | Svelte | 73.7 | Both are menu checkboxes. Both have a menu checkbox that can be on or off, be pressed and show content. | Only MenuCheckboxItem · bits-ui has a menu checkbox that can be disabled, react to focus and take focus. |
| [ContextMenuCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenucheckboxitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu checkboxes. Both can be pressed and appear only sometimes, and have a menu checkbox that can show content. | Only this one has a menu checkbox that can be on or off and be pressed. Only ContextMenuCheckboxItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [DropdownMenuCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenucheckboxitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu checkboxes. Both can be pressed and appear only sometimes, and have a menu checkbox that can show content. | Only this one has a menu checkbox that can be on or off and be pressed. Only DropdownMenuCheckboxItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenubarCheckboxItem](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarcheckboxitem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu checkboxes. Both can be pressed and appear only sometimes, and have a menu checkbox that can show content. | Only this one has a menu checkbox that can be on or off and be pressed. Only MenubarCheckboxItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenuCheckboxItem · @radix-ui/react-menu](../rhodist-pilot-primitives/radix-ui-react-menu-menucheckboxitem.md) | @radix-ui/react-menu | React | 64.5 | Both are menu checkboxes. Both can be pressed and appear only sometimes, and have a menu checkbox that can show content. | Only this one has a menu checkbox that can be on or off and be pressed. Only MenuCheckboxItem · @radix-ui/react-menu has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [NzCascader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both are menu checkboxes. Both can be pressed, appear only sometimes and show content, and have a menu checkbox. | Only this one has a menu checkbox that can be on or off. Only NzCascader has a list item that can react to hover and be pressed, and has a text field that can suggest entries. |
| [A11yMenu](../rhodist-pilot-spark-web/spark-a11ymenu.md) | spark | React | 59.7 | Both have a menu checkbox that can be on or off, be pressed and show content. | This one is a menu checkbox and A11yMenu is a region. Only A11yMenu has a menu radio button that can be on or off, be pressed and show content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
