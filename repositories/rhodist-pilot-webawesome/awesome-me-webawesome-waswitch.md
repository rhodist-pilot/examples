---
name: WaSwitch
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/switch/switch.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 77.18
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - labels from page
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
rhodist version: source-253f0ffe9790
---

# WaSwitch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaSwitch"]{0.8929, 1.0000, 0.9286, 0.2500, 0.8308, 0.1667, 0.9000, 0.5000, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 44.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: title. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: hint, title. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaSwitch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchTrigger: [0.45, 0.32]
    Toggle · fixture/feature-webcomponents-host: [0.44, 0.80]
    Switch · rc-component/switch: [0.42, 0.52]
    Switch · headlessui/vue: [0.41, 0.60]
    SwitchInput: [0.40, 0.62]
    Toggle · fixture/feature-angular-host: [0.40, 0.82]
    Switch · bits-ui: [0.38, 0.43]
    SwitchRoot: [0.35, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SwitchTrigger](../rhodist-pilot-primitives/radix-ui-react-switch-switchtrigger.md) | @radix-ui/react-switch | React | 66.1 | Both are switches. Both have a switch that can hold a value, be required, be disabled and be pressed. | Only this one has a switch that can work in a form, carry a description and respond to keys. Only SwitchTrigger has a switch that can show content and change a value. |
| [Toggle · @fixture/feature-webcomponents-host](../rhodist-pilot-known-components/fixture-feature-webcomponents-host-toggle.md) | @fixture/feature-webcomponents-host | Web Components | 95.5 | Both are switches. Both have a switch that can respond to keys, carry a label, be disabled and be pressed. | Only this one has a switch that can work in a form, hold a value and carry a description. Only Toggle · @fixture/feature-webcomponents-host has a switch that can take focus and change a value, and has text in a switch. |
| [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both are switches. Both have a switch that can respond to keys, be disabled, be pressed and be on or off. | Only this one has a switch that can work in a form, hold a value and carry a description. Only Switch · @rc-component/switch has a switch that can show content and change a value, and has text in a switch. |
| [Switch · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-switch.md) | @headlessui/vue | Vue | 83.1 | Both are switches. Both have a switch that can carry a description, respond to keys, carry a label and be pressed. | Only this one has a switch that can work in a form, hold a value and be required. Only Switch · @headlessui/vue has a checkbox that can be read-only and work in a form, and has a switch that can take focus. |
| [SwitchInput](../rhodist-pilot-spark-web/spark-ui-components-switchinput.md) | @spark-ui/components | React | 84.3 | Both are switches. Both have a switch that can be required, carry a label, be pressed and be on or off. | Only this one has a switch that can carry a description and respond to keys, and has a switch in text. Only SwitchInput has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
| [Toggle · @fixture/feature-angular-host](../rhodist-pilot-known-components/fixture-feature-angular-host-toggle.md) | @fixture/feature-angular-host | Angular | 96.2 | Both are switches. Both have a switch that can respond to keys, carry a label, be disabled and be pressed. | Only this one has a switch that can work in a form, hold a value and carry a description. Only Toggle · @fixture/feature-angular-host has a switch that can take focus, show content and change a value. |
| [Switch · bits-ui](../rhodist-pilot-bits-ui/bits-ui-switch.md) | bits-ui | Svelte | 72.7 | Both are switches. Both have a switch that can be required, respond to keys, be disabled and be pressed. | Only this one has a switch that can work in a form, hold a value and carry a description. Only Switch · bits-ui has a switch that can show content, has a text field that can be hidden, and has a checkbox that can be hidden. |
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 82.4 | Both are switches. Both have a switch that can be required, carry a label, be pressed and be on or off. | Only this one has a switch that can carry a description and respond to keys, and has text that can show content. Only SwitchRoot has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
