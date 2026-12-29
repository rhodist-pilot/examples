---
name: WaSelect
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/select/select.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 72.4
findings:
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - focus management
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaSelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaSelect"]{0.9570, 1.0000, 0.8090, 0.2857, 0.8615, 0.1667, 0.5283, 0.5000, 0.8000, 0.5000, 0.7000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 247.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 46.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 77.6 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 34 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 798 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: hint, label, name, placeholder. Add a type to each one. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: withClear / withHint / withLabel. Combine them into a single input that lists the options. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxCountries: [0.29, 0.27]
    ComboboxOpenOnFocus: [0.29, 0.27]
    ComboboxWithPureTailwind: [0.29, 0.27]
    VirtualExample: [0.28, 0.19]
    ComboboxVirtualWithEmptyStates: [0.28, 0.24]
    MultiSelect: [0.27, 0.24]
    ComboboxVirtualized: [0.27, 0.21]
    CommandPalette: [0.25, 0.17]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxCountries](../rhodist-pilot-headlessui/playground-vue-comboboxcountries.md) | playground-vue | Vue | 58.6 | Both have a combo box that can react to focus, take focus and suggest entries, and have a list box that can be pressed. | Only this one has a combo box that can carry a description, show a hint and be marked invalid. Only ComboboxCountries has a combo box that can track an active item, and has an option that can take focus and react to hover. Not found in either: what it is for. |
| [ComboboxOpenOnFocus](../rhodist-pilot-headlessui/playground-vue-comboboxopenonfocus.md) | playground-vue | Vue | 58.6 | Both have a combo box that can react to focus, take focus and suggest entries, and have a list box that can be pressed. | Only this one has a combo box that can carry a description, show a hint and be marked invalid. Only ComboboxOpenOnFocus has a combo box that can track an active item, and has an option that can take focus and react to hover. Not found in either: what it is for. |
| [ComboboxWithPureTailwind](../rhodist-pilot-headlessui/playground-vue-comboboxwithpuretailwind.md) | playground-vue | Vue | 58.6 | Both have a combo box that can react to focus, take focus and suggest entries, and have a list box that can be pressed. | Only this one has a combo box that can carry a description, show a hint and be marked invalid. Only ComboboxWithPureTailwind has a combo box that can track an active item, and has an option that can take focus and react to hover. Not found in either: what it is for. |
| [VirtualExample](../rhodist-pilot-headlessui/playground-vue-virtualexample.md) | playground-vue | Vue | 53.7 | Both have a combo box that can react to focus, take focus and suggest entries, and have a list box that can be pressed. | Only this one has a combo box that can carry a description, show a hint and be marked invalid. Only VirtualExample has a combo box that can track an active item, and has an option that can take focus and react to hover. Not found in either: what it is for. |
| [ComboboxVirtualWithEmptyStates](../rhodist-pilot-headlessui/playground-vue-comboboxvirtualwithemptystates.md) | playground-vue | Vue | 56.7 | Both have a combo box that can react to focus, take focus and suggest entries, and have a list box that can be pressed. | Only this one has a combo box that can carry a description, show a hint and be marked invalid. Only ComboboxVirtualWithEmptyStates has a combo box that can track an active item, and has an option that can take focus and react to hover. Not found in either: what it is for. |
| [MultiSelect](../rhodist-pilot-headlessui/playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) | playground-vue | Vue | 57.0 | Both have a combo box that can react to focus, take focus and suggest entries, and have a list box that can be pressed. | Only this one has a combo box that can carry a description, show a hint and be marked invalid. Only MultiSelect has a combo box that can track an active item, has a form that can submit a form, and has an option that can take focus. Not found in this one: what it is for. |
| [ComboboxVirtualized](../rhodist-pilot-headlessui/playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both have a combo box that can react to focus, take focus and suggest entries, and have a list box that can be pressed. | Only this one has a combo box that can carry a description, show a hint and be marked invalid. Only ComboboxVirtualized has an option that can hold a value and take focus, and has a combo box that can track an active item. Not found in this one: what it is for. |
| [CommandPalette](../rhodist-pilot-headlessui/playground-vue-commandpalette.md) | playground-vue | Vue | 52.4 | Both have a combo box that can react to focus, take focus and suggest entries, and have a list box that can be pressed. | Only this one has a combo box that can carry a description, show a hint and be marked invalid. Only CommandPalette has a combo box that can track an active item, and has an option that can take focus and react to hover. Not found in either: what it is for. |
