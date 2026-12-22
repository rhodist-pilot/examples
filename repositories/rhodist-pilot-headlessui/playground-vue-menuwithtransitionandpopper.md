---
name: MenuWithTransitionAndPopper
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/menu/menu-with-transition-and-popper.vue
framework: Vue
written or installed: written
owner: none
score: 60.62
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
rhodist version: source-28849daf2d67
---

# MenuWithTransitionAndPopper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuWithTransitionAndPopper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuWithTransitionAndPopper"]{1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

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
- **Bundle size.** The raw bundle is 64473 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `menu-with-transition-and-popper.vue:71`: Name "Menu" is reserved in HTML.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Menu"] --> c["MenuWithTransitionAndPopper"]
  p1["MenuButton"] --> c
  p2["MenuItem"] --> c
  p3["MenuItems"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MenuWithTransitionAndPopper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuWithTransitionAndPopper: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuWithFloatingUi: [0.63, 0.50]
    MenuWithPopper: [0.63, 0.50]
    MenuWithTransition: [0.63, 0.50]
    MultipleElements: [0.58, 0.49]
    Dialog: [0.50, 0.40]
    Menu: [0.38, 0.40]
    MenubarTrigger: [0.34, 0.67]
    MenuSubTrigger: [0.34, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only MenuWithFloatingUi can appear elsewhere on the page. Not found in either: what it is for. |
| [MenuWithPopper](playground-vue-menuwithpopper.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only MenuWithPopper can appear elsewhere on the page. Not found in either: what it is for. |
| [MenuWithTransition](playground-vue-menuwithtransition.md) | playground-vue | Vue | 60.6 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has a link. Not found in either: what it is for. |
| [MultipleElements](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) | playground-vue | Vue | 59.8 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has a link. Only MultipleElements has a text field that can show a hint. Not found in this one: what it is for. |
| [Dialog](playground-vue-dialog.md) | playground-vue | Vue | 54.5 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has an icon in text. Only Dialog can hold focus until dismissed and carry a description, and has text that can be hidden. Not found in either: what it is for. |
| [Menu](playground-vue-menu.md) | playground-vue | Vue | 54.8 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only this one has a menu item that can take focus, react to focus and react to hover. Not found in either: what it is for. |
| [MenubarTrigger](../rhodist-pilot-bits-ui/bits-ui-menubartrigger.md) | bits-ui | Svelte | 70.7 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one has a menu that can track an active item, respond to keys and carry a label. Only MenubarTrigger can appear only sometimes, and has room for content in a menu item and room for content. Not found in either: what it is for. |
| [MenuSubTrigger](../rhodist-pilot-bits-ui/bits-ui-menusubtrigger.md) | bits-ui | Svelte | 72.2 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one has a menu that can track an active item, respond to keys and carry a label. Only MenuSubTrigger can appear only sometimes, and has room for content in a menu item and room for content. Not found in either: what it is for. |
