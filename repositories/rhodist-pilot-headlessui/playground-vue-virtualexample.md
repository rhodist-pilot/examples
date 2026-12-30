---
name: VirtualExample
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/combobox/_virtual-example.vue
framework: Vue
written or installed: written
owner: none
score: 53.67
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - no known vulnerabilities
  - null tolerance
  - pluralization
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# VirtualExample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VirtualExample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["VirtualExample"]{1.0000, 1.0000, 0.4000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.5714, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: data, initial, virtual. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: data, initial, virtual. Add a type to each one. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Combobox"] --> c["VirtualExample"]
  p1["ComboboxButton"] --> c
  p2["ComboboxInput"] --> c
  p3["ComboboxLabel"] --> c
  p4["ComboboxOption"] --> c
  p5["ComboboxOptions"] --> c
  c --> u0["ComboboxVirtualized"]
```

**Components built on VirtualExample**

- [ComboboxVirtualized](playground-vue-comboboxvirtualized.md)

## Similarity

```mermaid
quadrantChart
    title VirtualExample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VirtualExample: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxVirtualized: [0.61, 0.53]
    ComboboxCountries: [0.60, 0.58]
    ComboboxOpenOnFocus: [0.60, 0.58]
    ComboboxWithPureTailwind: [0.60, 0.58]
    ComboboxVirtualWithEmptyStates: [0.59, 0.55]
    MultiSelect: [0.58, 0.56]
    CommandPalette: [0.57, 0.48]
    CommandPaletteWithGroups: [0.57, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only ComboboxVirtualized has an option in a combo box. Not found in this one: what it is for. |
| [ComboboxCountries](playground-vue-comboboxcountries.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a list item in a list box and text in a list item. Only ComboboxCountries has text in a list box. Not found in either: what it is for. |
| [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a list item in a list box and text in a list item. Only ComboboxOpenOnFocus has text in a list box. Not found in either: what it is for. |
| [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) | playground-vue | Vue | 58.6 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a list item in a list box and text in a list item. Only ComboboxWithPureTailwind has text in a list box. Not found in either: what it is for. |
| [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) | playground-vue | Vue | 56.7 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a list item in a list box and text in a list item. Only ComboboxVirtualWithEmptyStates has a heading in a list box, an icon in a list box and text in a list box. Not found in either: what it is for. |
| [MultiSelect](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) | playground-vue | Vue | 57.0 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one has a list box and text. Only MultiSelect has a form that can submit a form, and has a list box in a form and a button in a form. Not found in this one: what it is for. |
| [CommandPalette](playground-vue-commandpalette.md) | playground-vue | Vue | 52.4 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one can open a popup, and has a list item in a list box and a combo box in text. Only CommandPalette has an image that can show an image or media, and has an image in a list box and text in a list box. Not found in either: what it is for. |
| [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) | playground-vue | Vue | 52.7 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only this one can open a popup, and has a list item in a list box and a combo box in text. Only CommandPaletteWithGroups has an image that can show an image or media, and has an image in a list box and text in a list box. Not found in either: what it is for. |
