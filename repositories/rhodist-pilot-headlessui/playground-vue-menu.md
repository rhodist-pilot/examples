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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 8 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `menu.vue:52`: Name "Menu" is reserved in HTML.
  - `menu.vue:77`: Name "Menu" is reserved in HTML.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
