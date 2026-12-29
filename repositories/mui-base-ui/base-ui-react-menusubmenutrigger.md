---
name: MenuSubmenuTrigger
repository: mui/base-ui
source: menu/submenu-trigger/MenuSubmenuTrigger.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.6
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuSubmenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuSubmenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuSubmenuTrigger"]{1.0000, 1.0000, 0.8429, 0.4675, 0.8572, 0.6667, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onClick, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 34 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 10 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `MenuSubmenuTrigger.mjs:33`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuSubmenuTrigger.mjs:34`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuSubmenuTrigger.mjs:35`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 78.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MenuSubmenuTriggerPlain"] --> c["MenuSubmenuTrigger"]
  c --> u0["Menu.SubmenuTrigger"]
```

**Components built on MenuSubmenuTrigger**

- [Menu.SubmenuTrigger](../rhodist-pilot-spark-web/spark-ui-components-menu-submenutrigger.md)

## Similarity

```mermaid
quadrantChart
    title MenuSubmenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuSubmenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.SubmenuTrigger: [0.28, 0.51]
    RovingFocusGroupItem: [0.21, 0.27]
    ToolbarButton: [0.19, 0.45]
    ContextMenuContent: [0.19, 0.35]
    ContextMenuSubContent: [0.19, 0.35]
    DropdownMenuContent: [0.19, 0.42]
    DropdownMenuSubContent: [0.19, 0.37]
    MenubarContent: [0.19, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menu.SubmenuTrigger](../rhodist-pilot-spark-web/spark-ui-components-menu-submenutrigger.md) | @spark-ui/components | React | 80.0 | Both can control another part, react to focus, respond to keys and take focus. | Only Menu.SubmenuTrigger has an icon that can draw a picture. Not found in either: what it is for. |
| [RovingFocusGroupItem](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only RovingFocusGroupItem has text that can be pressed, and has room for content in text. Not found in either: what it is for. |
| [ToolbarButton](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 76.3 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only ToolbarButton has text that can be pressed, has a button that can be pressed, and has a button in text. Not found in this one: what it is for. |
| [ContextMenuContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenucontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only ContextMenuContent can be pressed. Not found in either: what it is for. |
| [ContextMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only ContextMenuSubContent can be pressed. Not found in this one: what it is for. |
| [DropdownMenuContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenucontent.md) | @radix-ui/react-dropdown-menu | React | 75.0 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only DropdownMenuContent can be pressed. Not found in either: what it is for. |
| [DropdownMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only DropdownMenuSubContent can be pressed. Not found in this one: what it is for. |
| [MenubarContent](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarcontent.md) | @radix-ui/react-menubar | React | 77.0 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only MenubarContent can be pressed. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
