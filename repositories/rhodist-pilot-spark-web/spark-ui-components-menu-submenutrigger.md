---
name: Menu.SubmenuTrigger
repository: rhodist-pilot/spark-web
source: packages/components/src/menu/MenuSubmenuTrigger.tsx
framework: React
written or installed: written
owner: none
score: 80.01
findings:
  - component description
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
rhodist version: source-104857db1256
---

# Menu.SubmenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu.SubmenuTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Menu.SubmenuTrigger"]{1.0000, 0.8889, 0.6250, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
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

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
  p0["ArrowVerticalRight"] --> c["Menu.SubmenuTrigger"]
  p1["BaseMenu.SubmenuTrigger"] --> c
  p2["Icon"] --> c
  c --> u0["A11yMenu"]
```

**Components built on Menu.SubmenuTrigger**

- [A11yMenu](spark-a11ymenu.md)

## Similarity

```mermaid
quadrantChart
    title Menu.SubmenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu.SubmenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    RovingFocusGroupItem: [0.30, 0.26]
    MenuSubmenuTrigger: [0.28, 0.49]
    NavigationMenuTrigger: [0.27, 0.62]
    ToolbarButton: [0.27, 0.44]
    SliderThumb: [0.27, 0.28]
    AlertDialog.Portal: [0.26, 0.29]
    ComboboxPortal: [0.26, 0.64]
    Dialog.Portal: [0.26, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RovingFocusGroupItem](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can react to focus, respond to keys and take focus, and have text that can show content. | Only this one can control another part, and has an icon that can show content and draw a picture. Only RovingFocusGroupItem has text that can be pressed, and has room for content in text. Not found in either: what it is for. |
| [MenuSubmenuTrigger](../mui-base-ui/base-ui-react-menusubmenutrigger.md) | @base-ui/react | React | 79.6 | Both can control another part, react to focus, respond to keys and take focus. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [NavigationMenuTrigger](../mui-base-ui/base-ui-react-navigationmenutrigger.md) | @base-ui/react | React | 87.2 | Both can control another part, take focus and appear only sometimes, and have text that can show content. | Only this one can react to focus and respond to keys, and has an icon that can show content. Only NavigationMenuTrigger has text that can be hidden. Not found in this one: what it is for. |
| [ToolbarButton](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 76.3 | Both can react to focus, respond to keys and take focus, and have text that can show content. | Only this one can control another part, and has an icon that can show content and draw a picture. Only ToolbarButton has text that can be pressed, has a button that can be pressed, and has a button in text. Not found in this one: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, take focus and appear only sometimes, and have text that can show content. | Only this one can control another part and react to focus, and has an icon that can show content. Only SliderThumb has room for content in text. Not found in either: what it is for. |
| [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md) | @spark-ui/components | React | 67.6 | Both can control another part, take focus and appear only sometimes, and have text that can show content. | Only this one can react to focus and respond to keys, and has an icon that can show content. Only AlertDialog.Portal can appear elsewhere on the page, and has text that can be hidden. Not found in either: what it is for. |
| [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md) | @base-ui/react | React | 88.6 | Both can control another part, take focus and appear only sometimes, and have text that can show content. | Only this one can react to focus and respond to keys, and has an icon that can show content. Only ComboboxPortal can appear elsewhere on the page, and has text that can be hidden. Not found in either: what it is for. |
| [Dialog.Portal](spark-ui-components-dialog-portal.md) | @spark-ui/components | React | 67.6 | Both can control another part, take focus and appear only sometimes, and have text that can show content. | Only this one can react to focus and respond to keys, and has an icon that can show content. Only Dialog.Portal can appear elsewhere on the page, and has text that can be hidden. Not found in either: what it is for. |
