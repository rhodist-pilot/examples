---
name: MultipleElements
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/listbox/multiple-elements.vue
framework: Vue
written or installed: written
owner: none
score: 55.71
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - form integration
  - labels from page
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

# MultipleElements

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MultipleElements
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["MultipleElements"]{0.8125, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.4571, 0.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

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
- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Listbox"] --> c["MultipleElements"]
  p1["ListboxButton"] --> c
  p2["ListboxLabel"] --> c
  p3["ListboxOption"] --> c
  p4["ListboxOptions"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MultipleElements
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MultipleElements: [0.93, 0.50] radius: 8, color: #1a7f37
    Listbox: [0.56, 0.47]
    MultiSelect: [0.48, 0.51]
    ComboboxCountries: [0.39, 0.55]
    ComboboxOpenOnFocus: [0.39, 0.55]
    ComboboxWithPureTailwind: [0.39, 0.55]
    VirtualExample: [0.39, 0.47]
    ComboboxVirtualWithEmptyStates: [0.38, 0.52]
    ComboboxVirtualized: [0.38, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Listbox](playground-vue-listbox.md) | playground-vue | Vue | 54.1 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only this one can appear only sometimes, and has a text field that can show a hint. Only Listbox has text in a list item. Not found in Listbox: what it is for. |
| [MultiSelect](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) | playground-vue | Vue | 56.5 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | This one is a text field and MultiSelect is a form. Only this one has a text field that can show a hint, and has an option and a list box. Only MultiSelect has a form that can submit a form, and has a list item in a form and an option in a form. |
| [ComboboxCountries](playground-vue-comboboxcountries.md) | playground-vue | Vue | 58.6 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has a text field that can show a hint. Only ComboboxCountries has a combo box that can track an active item, react to focus and take focus. Not found in ComboboxCountries: what it is for. |
| [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md) | playground-vue | Vue | 58.6 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has a text field that can show a hint. Only ComboboxOpenOnFocus has a combo box that can track an active item, react to focus and take focus. Not found in ComboboxOpenOnFocus: what it is for. |
| [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) | playground-vue | Vue | 58.6 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has a text field that can show a hint. Only ComboboxWithPureTailwind has a combo box that can track an active item, react to focus and take focus. Not found in ComboboxWithPureTailwind: what it is for. |
| [VirtualExample](playground-vue-virtualexample.md) | playground-vue | Vue | 53.7 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has a text field that can show a hint. Only VirtualExample has a combo box that can track an active item, react to focus and take focus. Not found in VirtualExample: what it is for. |
| [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) | playground-vue | Vue | 56.7 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | Only this one has a list box that can track an active item and run in a set direction, and has a text field that can show a hint. Only ComboboxVirtualWithEmptyStates has a combo box that can track an active item, react to focus and take focus. Not found in ComboboxVirtualWithEmptyStates: what it is for. |
| [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both have an option that can react to focus and take focus, and have a list box that can take several choices and carry a label. | This one is a text field and ComboboxVirtualized is a combo box. Only this one has a list box that can track an active item and run in a set direction, and has a text field that can show a hint. Only ComboboxVirtualized has a combo box that can track an active item, react to focus and take focus. |
