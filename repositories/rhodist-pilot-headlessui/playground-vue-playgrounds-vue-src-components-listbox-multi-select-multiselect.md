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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Debug leftovers.** Remove the debug artifact. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._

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
