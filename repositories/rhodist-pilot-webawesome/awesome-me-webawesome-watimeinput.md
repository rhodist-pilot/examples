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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 122650 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 21659 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 77.6 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **File size.** The component is 881 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Input count.** The component takes 22 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: autocomplete, hint, label, max, min, name. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withClear / withHint / withLabel / withNow. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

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
