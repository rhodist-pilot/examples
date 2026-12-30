---
name: MultiSelect
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/combobox/multi-select.vue
framework: Vue
written or installed: written
owner: none
score: 57.05
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - keyboard operability
  - no debug output
  - no known vulnerabilities
  - pluralization
  - semantic elements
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

# MultiSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MultiSelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["MultiSelect"]{0.8077, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 0.8333, 0.4320, 0.3200, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Combobox"] --> c["MultiSelect"]
  p1["ComboboxButton"] --> c
  p2["ComboboxInput"] --> c
  p3["ComboboxLabel"] --> c
  p4["ComboboxOption"] --> c
  p5["ComboboxOptions"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MultiSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MultiSelect · playground-vue: [0.93, 0.50] radius: 8, color: #1a7f37
    Form: [0.62, 0.53]
    MultiSelect · playground-vue: [0.62, 0.49]
    VirtualExample: [0.58, 0.44]
    ComboboxVirtualized: [0.56, 0.47]
    ComboboxCountries: [0.55, 0.53]
    ComboboxOpenOnFocus: [0.55, 0.53]
    ComboboxWithPureTailwind: [0.55, 0.53]
    ComboboxVirtualWithEmptyStates: [0.54, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form](playground-vue-form.md) | playground-vue | Vue | 58.8 | Both are forms. Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a list item in a list box and text in a list item. Only Form has a radio button that can carry a description, has a switch that can carry a description, and has a list box that can track an active item. |
| [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) | playground-vue | Vue | 56.5 | Both are forms. Both have an icon that can be pressed, have an option that can react to focus, have a form that can submit a form, and have a list box that can take several choices. | Only this one has a combo box that can track an active item, react to focus and take focus. Only MultiSelect · playground-vue has a list box that can track an active item and run in a set direction. |
| [VirtualExample](playground-vue-virtualexample.md) | playground-vue | Vue | 53.7 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a form that can submit a form, and has a list box in a form and a button in a form. Only VirtualExample has a list box and text. Not found in VirtualExample: what it is for. |
| [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | This one is a form and ComboboxVirtualized is a combo box. Only this one has a form that can submit a form, and has a list box in a form and a button in a form. Only ComboboxVirtualized has an option in a combo box, a list box and text. |
| [ComboboxCountries](playground-vue-comboboxcountries.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a form that can submit a form, and has a list box in a form and a list item in a list box. Only ComboboxCountries has text in a list box, a list box and text. Not found in ComboboxCountries: what it is for. |
| [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a form that can submit a form, and has a list box in a form and a list item in a list box. Only ComboboxOpenOnFocus has text in a list box, a list box and text. Not found in ComboboxOpenOnFocus: what it is for. |
| [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a form that can submit a form, and has a list box in a form and a list item in a list box. Only ComboboxWithPureTailwind has text in a list box, a list box and text. Not found in ComboboxWithPureTailwind: what it is for. |
| [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) | playground-vue | Vue | 56.7 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a form that can submit a form, and has a list box in a form and a list item in a list box. Only ComboboxVirtualWithEmptyStates has a heading in a list box, an icon in a list box and text in a list box. Not found in ComboboxVirtualWithEmptyStates: what it is for. |
