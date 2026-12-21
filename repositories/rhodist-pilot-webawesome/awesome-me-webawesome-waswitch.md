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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 44824 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: hint, title. _Effort: medium._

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
    SwitchRoot: [0.35, 0.57]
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
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 81.2 | Both are switches. Both have a switch that can be required, carry a label, be pressed and be on or off. | Only this one has a switch that can carry a description and respond to keys, and has text that can show content. Only SwitchRoot has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
