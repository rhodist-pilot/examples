---
name: MultiSelect
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/listbox/multi-select.vue
framework: Vue
written or installed: written
owner: none
score: 56.45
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
rhodist version: source-104857db1256
---

# MultiSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MultiSelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["MultiSelect"]{0.7692, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 0.8333, 0.4320, 0.3200, 0.5000, 0.7500, 1.0000}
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

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Listbox"] --> c["MultiSelect"]
  p1["ListboxButton"] --> c
  p2["ListboxLabel"] --> c
  p3["ListboxOption"] --> c
  p4["ListboxOptions"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MultiSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MultiSelect · playground-vue: [0.93, 0.50] radius: 8, color: #1a7f37
    MultiSelect · playground-vue: [0.62, 0.51]
    Form: [0.55, 0.54]
    Listbox: [0.51, 0.46]
    MultipleElements: [0.48, 0.49]
    VirtualExample: [0.37, 0.45]
    ComboboxVirtualized: [0.36, 0.48]
    ComboboxCountries: [0.36, 0.54]
    ComboboxOpenOnFocus: [0.36, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) | playground-vue | Vue | 57.0 | Both are forms. Both have an icon that can be pressed, have an option that can react to focus, have a form that can submit a form, and have a list box that can take several choices. | Only this one has a list box that can track an active item and run in a set direction. Only MultiSelect · playground-vue has a combo box that can track an active item, react to focus and take focus. |
| [Form](playground-vue-form.md) | playground-vue | Vue | 58.7 | Both are forms. Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only this one has text in a list item. Only Form has a radio button that can carry a description, has a switch that can carry a description, and has a checkbox that can be read-only. |
| [Listbox](playground-vue-listbox.md) | playground-vue | Vue | 54.1 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only this one has a form that can submit a form, and has a list item in a form and an option in a form. Only Listbox has an option, a list box and a list item. Not found in Listbox: what it is for. |
| [MultipleElements](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) | playground-vue | Vue | 55.7 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | This one is a form and MultipleElements is a text field. Only this one has a form that can submit a form, and has a list item in a form and an option in a form. Only MultipleElements has a text field that can show a hint, and has an option and a list box. |
| [VirtualExample](playground-vue-virtualexample.md) | playground-vue | Vue | 53.7 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has a form that can submit a form. Only VirtualExample has a combo box that can track an active item, react to focus and take focus. Not found in VirtualExample: what it is for. |
| [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | This one is a form and ComboboxVirtualized is a combo box. Only this one has a list box that can track an active item and run in a set direction, and has a form that can submit a form. Only ComboboxVirtualized has a combo box that can track an active item, react to focus and take focus. |
| [ComboboxCountries](playground-vue-comboboxcountries.md) | playground-vue | Vue | 58.6 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has a form that can submit a form. Only ComboboxCountries has a combo box that can track an active item, react to focus and take focus. Not found in ComboboxCountries: what it is for. |
| [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md) | playground-vue | Vue | 58.6 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has a form that can submit a form. Only ComboboxOpenOnFocus has a combo box that can track an active item, react to focus and take focus. Not found in ComboboxOpenOnFocus: what it is for. |
