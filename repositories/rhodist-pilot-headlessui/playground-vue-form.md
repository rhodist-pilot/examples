---
name: Form
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/combinations/form.vue
framework: Vue
written or installed: written
owner: none
score: 58.82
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

# Form

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Form
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Form"]{1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.3200, 0.0000, 0.7500, 1.0000}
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

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Combobox"] --> c["Form"]
  p1["ComboboxInput"] --> c
  p2["ComboboxOption"] --> c
  p3["ComboboxOptions"] --> c
  p4["Listbox"] --> c
  p5["ListboxButton"] --> c
  p6["ListboxOption"] --> c
  p7["ListboxOptions"] --> c
  p8["RadioGroup"] --> c
  p9["RadioGroupOption"] --> c
  p10["4 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Form: [0.93, 0.50] radius: 8, color: #1a7f37
    MultiSelect · playground-vue: [0.62, 0.47]
    MultiSelect · playground-vue: [0.55, 0.46]
    ComboboxCountries: [0.40, 0.50]
    ComboboxOpenOnFocus: [0.40, 0.50]
    ComboboxWithPureTailwind: [0.40, 0.50]
    ComboboxVirtualWithEmptyStates: [0.40, 0.46]
    VirtualExample: [0.39, 0.41]
    ComboboxVirtualized: [0.39, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) | playground-vue | Vue | 57.0 | Both are forms. Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a radio button that can carry a description, has a switch that can carry a description, and has a list box that can track an active item. Only MultiSelect · playground-vue has a list item in a list box and text in a list item. |
| [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) | playground-vue | Vue | 56.5 | Both are forms. Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only this one has a radio button that can carry a description, has a switch that can carry a description, and has a checkbox that can be read-only. Only MultiSelect · playground-vue has text in a list item. |
| [ComboboxCountries](playground-vue-comboboxcountries.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a radio button that can carry a description, has a switch that can carry a description, and has a list box that can track an active item. Only ComboboxCountries has a list box and text. Not found in ComboboxCountries: what it is for. |
| [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a radio button that can carry a description, has a switch that can carry a description, and has a list box that can track an active item. Only ComboboxOpenOnFocus has a list box and text. Not found in ComboboxOpenOnFocus: what it is for. |
| [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a radio button that can carry a description, has a switch that can carry a description, and has a list box that can track an active item. Only ComboboxWithPureTailwind has a list box and text. Not found in ComboboxWithPureTailwind: what it is for. |
| [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) | playground-vue | Vue | 56.7 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a radio button that can carry a description, has a switch that can carry a description, and has a list box that can track an active item. Only ComboboxVirtualWithEmptyStates has a heading in a list box, an icon in a list box and a list box. Not found in ComboboxVirtualWithEmptyStates: what it is for. |
| [VirtualExample](playground-vue-virtualexample.md) | playground-vue | Vue | 53.7 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a radio button that can carry a description, has a switch that can carry a description, and has a list box that can track an active item. Only VirtualExample has a list item in a list box, a list box and text in a list item. Not found in VirtualExample: what it is for. |
| [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | This one is a form and ComboboxVirtualized is a combo box. Only this one has a radio button that can carry a description, has a switch that can carry a description, and has a list box that can track an active item. Only ComboboxVirtualized has a list item in a list box, an option in a combo box and a list box. |
