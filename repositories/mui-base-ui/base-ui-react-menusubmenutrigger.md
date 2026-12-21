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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClick, id. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 34. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 10 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `MenuSubmenuTrigger.mjs:33`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuSubmenuTrigger.mjs:34`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuSubmenuTrigger.mjs:35`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 78900 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
    ToolbarButton: [0.19, 0.43]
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
| [ToolbarButton](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 75.5 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only ToolbarButton has text that can be pressed, has a button that can be pressed, and has a button in text. Not found in this one: what it is for. |
| [ContextMenuContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenucontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only ContextMenuContent can be pressed. Not found in either: what it is for. |
| [ContextMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only ContextMenuSubContent can be pressed. Not found in this one: what it is for. |
| [DropdownMenuContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenucontent.md) | @radix-ui/react-dropdown-menu | React | 75.0 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only DropdownMenuContent can be pressed. Not found in either: what it is for. |
| [DropdownMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only DropdownMenuSubContent can be pressed. Not found in this one: what it is for. |
| [MenubarContent](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarcontent.md) | @radix-ui/react-menubar | React | 77.0 | Both can react to focus, respond to keys, take focus and appear only sometimes. | Only this one can control another part. Only MenubarContent can be pressed. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
