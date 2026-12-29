---
name: WaOption
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/option/option.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 74.04
findings:
  - changelog
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - loading state handling
  - no known vulnerabilities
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

# WaOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaOption"]{1.0000, 1.0000, 0.8571, 0.2143, 0.6000, 0.1667, 0.9167, 0.5000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 139.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: selected. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: value. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaOption: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectItem · bits-ui: [0.60, 0.48]
    CommandItem: [0.55, 0.42]
    CommandLinkItem: [0.55, 0.42]
    ComboboxOption: [0.55, 0.55]
    ListboxOption: [0.55, 0.60]
    SelectItem · radix-ui/react-select: [0.47, 0.48]
    SelectItem · base-ui/react: [0.47, 0.66]
    Select.Item: [0.46, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectitem.md) | bits-ui | Svelte | 73.1 | Both are options. Both have an option that can react to hover, be selected and show content, and have room for content in an option. | Only this one has an option that can be disabled, and has text that can be hidden. Only SelectItem · bits-ui has an option that can be pressed, and has room for content. |
| [CommandItem](../rhodist-pilot-bits-ui/bits-ui-commanditem.md) | bits-ui | Svelte | 69.3 | Both have an option that can react to hover, be disabled, be selected and show content. | Only this one has text that can be hidden. Only CommandItem has an option that can be pressed, and has room for content. Not found in CommandItem: what it is for. |
| [CommandLinkItem](../rhodist-pilot-bits-ui/bits-ui-commandlinkitem.md) | bits-ui | Svelte | 69.3 | Both have an option that can react to hover, be disabled, be selected and show content. | Only this one has text that can be hidden. Only CommandLinkItem has an option that can be pressed, and has room for content. Not found in CommandLinkItem: what it is for. |
| [ComboboxOption](../rhodist-pilot-headlessui/headlessui-vue-comboboxoption.md) | @headlessui/vue | Vue | 77.3 | Both are options. Both have an option that can react to hover, be disabled, be selected and show content. | Only this one can appear only sometimes, has text that can be hidden, and has room for content in an option. Only ComboboxOption has an option that can react to focus, take focus and be pressed. |
| [ListboxOption](../rhodist-pilot-headlessui/headlessui-vue-listboxoption.md) | @headlessui/vue | Vue | 80.2 | Both are options. Both have an option that can react to hover, be disabled, be selected and show content. | Only this one can appear only sometimes, has text that can be hidden, and has room for content in an option. Only ListboxOption has an option that can react to focus, take focus and be pressed. |
| [SelectItem · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectitem.md) | @radix-ui/react-select | React | 72.8 | Both are options. Both have an option that can react to hover, be disabled, be selected and show content. | Only this one can appear only sometimes, has text that can be hidden, and has room for content in an option. Only SelectItem · @radix-ui/react-select has an option that can carry a label, respond to keys and react to focus. |
| [SelectItem · @base-ui/react](../mui-base-ui/base-ui-react-selectitem.md) | @base-ui/react | React | 83.4 | Both are options. Both have an option that can react to hover, be selected and show content. | Only this one has an option that can be disabled, has text that can be hidden, and has room for content in an option. Only SelectItem · @base-ui/react has an option that can respond to keys, take focus and be pressed. |
| [Select.Item](../rhodist-pilot-spark-web/spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both are options. Both have an option that can be disabled and show content, and have room for content in an option. | Only this one has an option that can react to hover and be selected, and has text that can be hidden. Only Select.Item has an option that can hold a value. |
