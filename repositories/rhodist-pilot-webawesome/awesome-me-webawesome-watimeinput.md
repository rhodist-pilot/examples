---
name: WaTimeInput
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/time-input/time-input.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.6
findings:
  - boolean input hygiene
  - changelog
  - component description
  - error containment
  - few inputs
  - few runtime dependencies
  - focus management
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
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

# WaTimeInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaTimeInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaTimeInput"]{0.9293, 1.0000, 0.7554, 0.2857, 0.9231, 0.1667, 0.6053, 0.5000, 1.0000, 0.5000, 0.7000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 122.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 21.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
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

- **File size.** The component is 881 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input count.** The component takes 22 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: autocomplete, hint, label, max, min, name. Add a type to each one. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: withClear / withHint / withLabel / withNow. Combine them into a single input that lists the options. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaTimeInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaTimeInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Listbox: [0.24, 0.17]
    MultipleElements: [0.24, 0.20]
    MultiSelect: [0.23, 0.21]
    WaNumberInput: [0.22, 0.55]
    ComboboxCountries: [0.19, 0.25]
    ComboboxOpenOnFocus: [0.19, 0.25]
    ComboboxWithPureTailwind: [0.19, 0.25]
    VirtualExample: [0.19, 0.17]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Listbox](../rhodist-pilot-headlessui/playground-vue-listbox.md) | playground-vue | Vue | 54.1 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only this one has a date field that can move in steps and suggest entries, and has a number field that can describe its value in words. Only Listbox has an option that can react to focus and react to hover, and has a list box that can take several choices. Not found in either: what it is for. |
| [MultipleElements](../rhodist-pilot-headlessui/playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) | playground-vue | Vue | 55.7 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only this one has a date field that can move in steps and suggest entries, and has a number field that can describe its value in words. Only MultipleElements has an option that can react to focus and react to hover, and has a list box that can take several choices. Not found in this one: what it is for. |
| [MultiSelect](../rhodist-pilot-headlessui/playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) | playground-vue | Vue | 56.5 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only this one has a date field that can move in steps and suggest entries, and has a number field that can describe its value in words. Only MultiSelect has an option that can react to focus, has a form that can submit a form, and has a list box that can take several choices. Not found in this one: what it is for. |
| [WaNumberInput](awesome-me-webawesome-wanumberinput.md) | @awesome.me/webawesome | Lit | 76.5 | Both have a number field that can carry a description, ask for a kind of keyboard, respond to keys and carry a label. | Only this one has a number field that can show content, and has a date field that can move in steps and suggest entries. Only WaNumberInput has a number field that can take focus when shown, work in a form and show a hint. Not found in this one: what it is for. |
| [ComboboxCountries](../rhodist-pilot-headlessui/playground-vue-comboboxcountries.md) | playground-vue | Vue | 58.6 | Both have a list box that can be pressed and carry a label, and have an option that can take focus and be disabled. | Only this one has a date field that can move in steps and suggest entries, and has a number field that can describe its value in words. Only ComboboxCountries has a combo box that can track an active item, react to focus and respond to keys. Not found in either: what it is for. |
| [ComboboxOpenOnFocus](../rhodist-pilot-headlessui/playground-vue-comboboxopenonfocus.md) | playground-vue | Vue | 58.6 | Both have a list box that can be pressed and carry a label, and have an option that can take focus and be disabled. | Only this one has a date field that can move in steps and suggest entries, and has a number field that can describe its value in words. Only ComboboxOpenOnFocus has a combo box that can track an active item, react to focus and respond to keys. Not found in either: what it is for. |
| [ComboboxWithPureTailwind](../rhodist-pilot-headlessui/playground-vue-comboboxwithpuretailwind.md) | playground-vue | Vue | 58.6 | Both have a list box that can be pressed and carry a label, and have an option that can take focus and be disabled. | Only this one has a date field that can move in steps and suggest entries, and has a number field that can describe its value in words. Only ComboboxWithPureTailwind has a combo box that can track an active item, react to focus and respond to keys. Not found in either: what it is for. |
| [VirtualExample](../rhodist-pilot-headlessui/playground-vue-virtualexample.md) | playground-vue | Vue | 53.7 | Both have a list box that can be pressed and carry a label, and have an option that can take focus and be disabled. | Only this one has a date field that can move in steps and suggest entries, and has a number field that can describe its value in words. Only VirtualExample has a combo box that can track an active item, react to focus and respond to keys. Not found in either: what it is for. |
