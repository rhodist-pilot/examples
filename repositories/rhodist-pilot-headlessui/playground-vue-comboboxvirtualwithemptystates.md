---
name: ComboboxVirtualWithEmptyStates
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/combobox/combobox-virtual-with-empty-states.vue
framework: Vue
written or installed: written
owner: none
score: 56.69
findings:
  - button name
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

# ComboboxVirtualWithEmptyStates

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxVirtualWithEmptyStates
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ComboboxVirtualWithEmptyStates"]{0.6923, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.2500, 0.7500, 1.0000}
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

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Combobox"] --> c["ComboboxVirtualWithEmptyStates"]
  p1["ComboboxButton"] --> c
  p2["ComboboxInput"] --> c
  p3["ComboboxLabel"] --> c
  p4["ComboboxOption"] --> c
  p5["ComboboxOptions"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ComboboxVirtualWithEmptyStates
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxVirtualWithEmptyStates: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxCountries: [0.61, 0.53]
    ComboboxOpenOnFocus: [0.61, 0.53]
    ComboboxWithPureTailwind: [0.61, 0.53]
    VirtualExample: [0.59, 0.45]
    CommandPalette: [0.58, 0.43]
    CommandPaletteWithGroups: [0.58, 0.43]
    ComboboxVirtualized: [0.58, 0.48]
    MultiSelect: [0.54, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxCountries](playground-vue-comboboxcountries.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a heading in a list box and an icon in a list box. Not found in either: what it is for. |
| [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a heading in a list box and an icon in a list box. Not found in either: what it is for. |
| [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a heading in a list box and an icon in a list box. Not found in either: what it is for. |
| [VirtualExample](playground-vue-virtualexample.md) | playground-vue | Vue | 53.7 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a heading in a list box, an icon in a list box and text in a list box. Only VirtualExample has a list item in a list box and text in a list item. Not found in either: what it is for. |
| [CommandPalette](playground-vue-commandpalette.md) | playground-vue | Vue | 52.4 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one can open a popup, and has a heading in a list box and an icon in a list box. Only CommandPalette has an image that can show an image or media, and has an image in a list box. Not found in either: what it is for. |
| [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) | playground-vue | Vue | 52.7 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one can open a popup, and has a heading in a list box and an icon in a list box. Only CommandPaletteWithGroups has an image that can show an image or media, and has an image in a list box. Not found in either: what it is for. |
| [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a heading in a list box, an icon in a list box and text in a list box. Only ComboboxVirtualized has a list item in a list box, an option in a combo box and text in a list item. Not found in this one: what it is for. |
| [MultiSelect](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) | playground-vue | Vue | 57.0 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a heading in a list box, an icon in a list box and text in a list box. Only MultiSelect has a form that can submit a form, and has a list box in a form and a list item in a list box. Not found in this one: what it is for. |
