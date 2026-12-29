---
name: MultipleElements
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/menu/multiple-elements.vue
framework: Vue
written or installed: written
owner: none
score: 59.81
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - form integration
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

# MultipleElements

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MultipleElements
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["MultipleElements"]{1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.0000, 0.6000, 1.0000}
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

- **Translatable text.** The component has 16 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `multiple-elements.vue:108`: Name "Menu" is reserved in HTML.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Menu"] --> c["MultipleElements"]
  p1["MenuButton"] --> c
  p2["MenuItem"] --> c
  p3["MenuItems"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MultipleElements
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MultipleElements · playground-vue: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuWithTransition: [0.59, 0.51]
    MenuWithTransitionAndPopper: [0.58, 0.51]
    MenuWithFloatingUi: [0.57, 0.51]
    MenuWithPopper: [0.57, 0.51]
    Dialog: [0.48, 0.41]
    MultipleElements · playground-vue: [0.37, 0.43]
    Menu: [0.35, 0.42]
    Home: [0.34, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuWithTransition](playground-vue-menuwithtransition.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has a text field that can show a hint. Not found in MenuWithTransition: what it is for. |
| [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has a text field that can show a hint. Only MenuWithTransitionAndPopper has a link. Not found in MenuWithTransitionAndPopper: what it is for. |
| [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has a text field that can show a hint. Only MenuWithFloatingUi can appear elsewhere on the page, and has a link. Not found in MenuWithFloatingUi: what it is for. |
| [MenuWithPopper](playground-vue-menuwithpopper.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has a text field that can show a hint. Only MenuWithPopper can appear elsewhere on the page, and has a link. Not found in MenuWithPopper: what it is for. |
| [Dialog](playground-vue-dialog.md) | playground-vue | Vue | 54.5 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has a text field that can show a hint, and has an icon in text. Only Dialog can hold focus until dismissed and carry a description, and has text that can be hidden. Not found in Dialog: what it is for. |
| [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) | playground-vue | Vue | 55.7 | Both are text fields. Both can track an active item, open a popup and open and close, and have a text field that can show a hint. | Only this one has a menu that can track an active item and take focus, and has a menu item that can take focus. Only MultipleElements · playground-vue has a list box that can track an active item, run in a set direction and take focus. |
| [Menu](playground-vue-menu.md) | playground-vue | Vue | 54.8 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has a menu item that can take focus, react to focus and react to hover. Not found in Menu: what it is for. |
| [Home](playground-react-playgrounds-react-page-examples-menu-multiple-elements-home.md) | playground-react | React | 52.3 | Both are text fields. Both have a link that can be disabled and go somewhere, and have a text field that can show a hint. | Only this one has a menu that can track an active item, respond to keys and carry a label. Only Home has a link and room for content. |
