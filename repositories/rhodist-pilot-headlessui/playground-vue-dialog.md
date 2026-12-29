---
name: Dialog
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/dialog/dialog.vue
framework: Vue
written or installed: written
owner: none
score: 54.46
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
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
rhodist version: source-104857db1256
---

# Dialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Dialog"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.9167, 0.4320, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 15 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 82.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 4 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `dialog.vue:194`: Name "Dialog" is reserved in HTML.
  - `dialog.vue:234`: Name "Button" is reserved in HTML.
  - `dialog.vue:236`: Name "Dialog" is reserved in HTML.
  - `dialog.vue:240`: Name "Menu" is reserved in HTML.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Dialog · playground-vue"]
  p1["Dialog · @headlessui/vue"] --> c
  p2["DialogPanel"] --> c
  p3["DialogTitle"] --> c
  p4["Flatpickr"] --> c
  p5["Menu"] --> c
  p6["MenuButton"] --> c
  p7["MenuItem"] --> c
  p8["MenuItems"] --> c
  p9["Nested"] --> c
  p10["3 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuWithFloatingUi: [0.52, 0.60]
    MenuWithPopper: [0.52, 0.60]
    MenuWithTransition: [0.50, 0.60]
    MenuWithTransitionAndPopper: [0.50, 0.60]
    MultipleElements: [0.48, 0.59]
    Menu: [0.29, 0.51]
    MenubarTrigger: [0.28, 0.77]
    MenuSubTrigger: [0.28, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one can hold focus until dismissed and carry a description, and has text that can be hidden. Only MenuWithFloatingUi has an icon in text. Not found in either: what it is for. |
| [MenuWithPopper](playground-vue-menuwithpopper.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one can hold focus until dismissed and carry a description, and has text that can be hidden. Only MenuWithPopper has an icon in text. Not found in either: what it is for. |
| [MenuWithTransition](playground-vue-menuwithtransition.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one can hold focus until dismissed and carry a description, and has text that can be hidden. Only MenuWithTransition has an icon in text. Not found in either: what it is for. |
| [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one can hold focus until dismissed and carry a description, and has text that can be hidden. Only MenuWithTransitionAndPopper has an icon in text. Not found in either: what it is for. |
| [MultipleElements](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) | playground-vue | Vue | 59.8 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one can hold focus until dismissed and carry a description, and has text that can be hidden. Only MultipleElements has a text field that can show a hint, and has an icon in text. Not found in this one: what it is for. |
| [Menu](playground-vue-menu.md) | playground-vue | Vue | 54.8 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one can hold focus until dismissed, and has a menu item that can take focus and react to focus. Only Menu has an icon in text. Not found in either: what it is for. |
| [MenubarTrigger](../rhodist-pilot-bits-ui/bits-ui-menubartrigger.md) | bits-ui | Svelte | 70.7 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one has a menu that can track an active item, respond to keys and carry a label. Only MenubarTrigger has room for content in a menu item. Not found in either: what it is for. |
| [MenuSubTrigger](../rhodist-pilot-bits-ui/bits-ui-menusubtrigger.md) | bits-ui | Svelte | 72.2 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one has a menu that can track an active item, respond to keys and carry a label. Only MenuSubTrigger has room for content in a menu item. Not found in either: what it is for. |
