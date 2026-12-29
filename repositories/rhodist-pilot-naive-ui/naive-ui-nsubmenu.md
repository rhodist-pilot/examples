---
name: NSubmenu
repository: rhodist-pilot/naive-ui
source: src/menu/src/Submenu.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 69.04
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - focus management
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NSubmenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NSubmenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NSubmenu"]{0.8571, 1.0000, 0.8208, 0.2143, 0.0000, 0.5000, 0.9875, 1.0000, 0.5833, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: rawNodes, tmNodes, tmNode, disabled, icon, onClick, domId, virtualChildActive, isEllipsisPlaceholder. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 162.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 275.7 KB of code from outside its repository, mostly from lodash-es, vueuc, treemate. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 22.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: tmNode. Show a fallback when one is missing, or declare its type. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: rawNodes, tmNodes, tmNode, icon, onClick. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NDropdown"] --> c["NSubmenu"]
  p1["NFadeInExpandTransition"] --> c
  p2["NMenuOptionContent"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NSubmenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NSubmenu: [0.93, 0.50] radius: 8, color: #1a7f37
    MessageProvider: [0.39, 0.48]
    BackTop: [0.38, 0.47]
    SelectionMenu: [0.37, 0.52]
    MessageEnvironment: [0.36, 0.48]
    ComponentQuickActionsMenu: [0.35, 0.42]
    ConfiguratorComponentMenu: [0.35, 0.42]
    CollapseItem: [0.34, 0.44]
    NMenuOption: [0.33, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MessageProvider](naive-ui-messageprovider.md) | naive-ui | Vue | 67.5 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one has a menu that can open and close, and has a menu item in a menu. Not found in MessageProvider: what it is for. |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form and react to hover, and has a menu that can open and close. Not found in BackTop: what it is for and what it is made of. |
| [SelectionMenu](naive-ui-selectionmenu.md) | naive-ui | Vue | 70.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form, and has a menu that can open and close. Not found in SelectionMenu: what it is for. |
| [MessageEnvironment](naive-ui-messageenvironment.md) | naive-ui | Vue | 67.8 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one can appear elsewhere on the page, and has a menu that can open and close. Not found in MessageEnvironment: what it is for. |
| [ComponentQuickActionsMenu](../rhodist-pilot-spark-android/spark-catalog-componentquickactionsmenu.md) | spark-catalog | Jetpack Compose | 64.0 | Both are menus. Both can carry a label and be pressed, have a menu that can open and close, and have a menu item in a menu. | Only this one can work in a form, has a menu that can show content, and has text that can be disabled. Only ComponentQuickActionsMenu has an image that can show an image or media and carry a label. |
| [ConfiguratorComponentMenu](../rhodist-pilot-spark-android/spark-catalog-configuratorcomponentmenu.md) | spark-catalog | Jetpack Compose | 64.1 | Both are menus. Both can carry a label and be pressed, have a menu that can open and close, and have a menu item in a menu. | Only this one can work in a form, has a menu that can show content, and has text that can be disabled. Only ConfiguratorComponentMenu has an image that can show an image or media and carry a label. |
| [CollapseItem](naive-ui-collapseitem.md) | naive-ui | Vue | 65.4 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one can react to hover and appear elsewhere on the page, and has a menu that can open and close. Not found in CollapseItem: what it is for. |
| [NMenuOption](naive-ui-nmenuoption.md) | naive-ui | Vue | 72.8 | Both have text that can be disabled, carry a label, be pressed and be hidden. | This one is a menu and NMenuOption is a menu item. Only this one can work in a form, and has a menu that can open and close and show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
