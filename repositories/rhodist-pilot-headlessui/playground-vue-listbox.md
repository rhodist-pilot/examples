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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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
