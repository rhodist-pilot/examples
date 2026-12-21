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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: rawNodes, tmNodes, tmNode, disabled, icon, onClick, domId, virtualChildActive, isEllipsisPlaceholder. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 162193 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 275.7 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 22838 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'tmNode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: rawNodes, tmNodes, tmNode, icon, onClick. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
