---
name: Menu.RadioItem
repository: rhodist-pilot/spark-web
source: packages/components/src/menu/MenuRadioItem.tsx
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
rhodist version: source-253f0ffe9790
---

# Menu.RadioItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu.RadioItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Menu.RadioItem"]{1.0000, 0.8889, 0.8125, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: ref, children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseMenu.RadioItem"] --> c["Menu.RadioItem"]
  p1["BaseMenu.RadioItemIndicator"] --> c
  p2["Check"] --> c
  p3["Icon"] --> c
  c --> u0["A11yMenu"]
```

**Components built on Menu.RadioItem**

- [A11yMenu](spark-a11ymenu.md)

## Similarity

```mermaid
quadrantChart
    title Menu.RadioItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu.RadioItem: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuRadioItem · base-ui/react: [0.69, 0.58]
    MenuRadioItem · bits-ui: [0.41, 0.34]
    ContextMenuRadioItem: [0.26, 0.31]
    DropdownMenuRadioItem: [0.26, 0.33]
    MenubarRadioItem: [0.26, 0.29]
    MenuRadioItem · radix-ui/react-menu: [0.26, 0.18]
    SwitchUIView: [0.22, 0.17]
    ProgressTracker.StepIndicator: [0.22, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuRadioItem · @base-ui/react](../mui-base-ui/base-ui-react-menuradioitem.md) | @base-ui/react | React | 86.8 | Both are menu radio buttons. Both have a menu radio button that can be on or off, be pressed and show content. | Only this one has text that can be hidden and show content. |
| [MenuRadioItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menuradioitem.md) | bits-ui | Svelte | 72.7 | Both are menu radio buttons. Both have a menu radio button that can be on or off, be pressed and show content. | Only this one has text that can be hidden and show content. Only MenuRadioItem · bits-ui has a menu radio button that can be disabled, react to focus and take focus. |
| [ContextMenuRadioItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradioitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu radio buttons. Both can be pressed and appear only sometimes, have a menu radio button that can show content, and have text that can show content. | Only this one has a menu radio button that can be on or off and be pressed, and has text that can be hidden. Only ContextMenuRadioItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [DropdownMenuRadioItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradioitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu radio buttons. Both can be pressed and appear only sometimes, have a menu radio button that can show content, and have text that can show content. | Only this one has a menu radio button that can be on or off and be pressed, and has text that can be hidden. Only DropdownMenuRadioItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenubarRadioItem](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarradioitem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu radio buttons. Both can be pressed and appear only sometimes, have a menu radio button that can show content, and have text that can show content. | Only this one has a menu radio button that can be on or off and be pressed, and has text that can be hidden. Only MenubarRadioItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenuRadioItem · @radix-ui/react-menu](../rhodist-pilot-primitives/radix-ui-react-menu-menuradioitem.md) | @radix-ui/react-menu | React | 62.9 | Both are menu radio buttons. Both can be pressed and appear only sometimes, have a menu radio button that can show content, and have text that can show content. | Only this one has a menu radio button that can be on or off and be pressed, and has text that can be hidden. Only MenuRadioItem · @radix-ui/react-menu has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [SwitchUIView](../rhodist-pilot-spark-ios/spark-switchuiview.md) | Spark | UIKit | 62.2 | Both can be pressed, and have text that can be hidden and show content. | Only this one can appear only sometimes, and has a menu radio button that can be on or off and show content. Only SwitchUIView can take drag and drop and describe its value in words, and has an image that can show an image or media. Not found in SwitchUIView: what it is for. |
| [ProgressTracker.StepIndicator](spark-ui-components-progresstracker-stepindicator.md) | @spark-ui/components | React | 76.9 | Both can appear only sometimes, have text that can be hidden and show content, and have an icon that can show content. | Only this one has a menu radio button that can be on or off, be pressed and show content. Not found in ProgressTracker.StepIndicator: what it is for and what it is made of. |
