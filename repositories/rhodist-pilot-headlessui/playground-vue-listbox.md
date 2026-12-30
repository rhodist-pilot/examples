---
name: Listbox
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/listbox/listbox.vue
framework: Vue
written or installed: written
owner: none
score: 54.06
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - no known vulnerabilities
  - pluralization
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

# Listbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Listbox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Listbox"]{1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.5334, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Listbox · @headlessui/vue"] --> c["Listbox · playground-vue"]
  p1["ListboxButton"] --> c
  p2["ListboxLabel"] --> c
  p3["ListboxOption"] --> c
  p4["ListboxOptions"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Listbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Listbox: [0.93, 0.50] radius: 8, color: #1a7f37
    MultipleElements: [0.56, 0.53]
    MultiSelect: [0.51, 0.54]
    VirtualExample: [0.42, 0.49]
    ComboboxCountries: [0.41, 0.58]
    ComboboxOpenOnFocus: [0.41, 0.58]
    ComboboxWithPureTailwind: [0.41, 0.58]
    ComboboxVirtualized: [0.41, 0.52]
    ComboboxVirtualWithEmptyStates: [0.40, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MultipleElements](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) | playground-vue | Vue | 55.7 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only this one has text in a list item. Only MultipleElements can appear only sometimes, and has a text field that can show a hint. Not found in this one: what it is for. |
| [MultiSelect](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) | playground-vue | Vue | 56.5 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only this one has an option, a list box and a list item. Only MultiSelect has a form that can submit a form, and has a list item in a form and an option in a form. Not found in this one: what it is for. |
| [VirtualExample](playground-vue-virtualexample.md) | playground-vue | Vue | 53.7 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction. Only VirtualExample has a combo box that can track an active item, react to focus and take focus. Not found in either: what it is for. |
| [ComboboxCountries](playground-vue-comboboxcountries.md) | playground-vue | Vue | 58.6 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has text in a list item. Only ComboboxCountries has a combo box that can track an active item, react to focus and take focus. Not found in either: what it is for. |
| [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md) | playground-vue | Vue | 58.6 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has text in a list item. Only ComboboxOpenOnFocus has a combo box that can track an active item, react to focus and take focus. Not found in either: what it is for. |
| [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) | playground-vue | Vue | 58.6 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has text in a list item. Only ComboboxWithPureTailwind has a combo box that can track an active item, react to focus and take focus. Not found in either: what it is for. |
| [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction. Only ComboboxVirtualized has a combo box that can track an active item, react to focus and take focus. Not found in this one: what it is for. |
| [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) | playground-vue | Vue | 56.7 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has text in a list item. Only ComboboxVirtualWithEmptyStates has a combo box that can track an active item, react to focus and take focus. Not found in either: what it is for. |
