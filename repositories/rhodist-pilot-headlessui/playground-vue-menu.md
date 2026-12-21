---
name: Menu
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/menu/menu.vue
framework: Vue
written or installed: written
owner: none
score: 54.78
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Menu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Menu"]{1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 8 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `menu.vue:52`: Name "Menu" is reserved in HTML.
  - `menu.vue:77`: Name "Menu" is reserved in HTML.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CustomMenuItem"] --> c["Menu · playground-vue"]
  p1["Menu · @headlessui/vue"] --> c
  p2["MenuButton"] --> c
  p3["MenuItems"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Menu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItems: [0.43, 0.97]
    MenuWithTransition: [0.39, 0.60]
    MenuWithTransitionAndPopper: [0.38, 0.60]
    MenuWithFloatingUi: [0.37, 0.60]
    MenuWithPopper: [0.37, 0.60]
    MultipleElements: [0.35, 0.58]
    Dialog: [0.29, 0.49]
    ComboboxButton: [0.22, 0.94]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuItems](headlessui-vue-menuitems.md) | @headlessui/vue | Vue | 84.4 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one can open a popup, open and close and control another part. Not found in this one: what it is for. |
| [MenuWithTransition](playground-vue-menuwithtransition.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only MenuWithTransition has a menu item that can take focus, react to focus and react to hover. Not found in either: what it is for. |
| [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only MenuWithTransitionAndPopper has a menu item that can take focus, react to focus and react to hover. Not found in either: what it is for. |
| [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only MenuWithFloatingUi has a menu item that can take focus, react to focus and react to hover. Not found in either: what it is for. |
| [MenuWithPopper](playground-vue-menuwithpopper.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only MenuWithPopper has a menu item that can take focus, react to focus and react to hover. Not found in either: what it is for. |
| [MultipleElements](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) | playground-vue | Vue | 59.8 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only MultipleElements has a menu item that can take focus, react to focus and react to hover. Not found in this one: what it is for. |
| [Dialog](playground-vue-dialog.md) | playground-vue | Vue | 54.5 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has an icon in text. Only Dialog can hold focus until dismissed, and has a menu item that can take focus and react to focus. Not found in either: what it is for. |
| [ComboboxButton](headlessui-vue-comboboxbutton.md) | @headlessui/vue | Vue | 81.3 | Both can open a popup, open and close, control another part and respond to keys. | Only this one has a menu that can track an active item, and has an icon in text. Only ComboboxButton can be disabled. Not found in either: what it is for. |
