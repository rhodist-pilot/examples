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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: data, initial, virtual. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: data, initial, virtual. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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
