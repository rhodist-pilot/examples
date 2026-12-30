---
name: Switch
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/switch/switch.vue
framework: Vue
written or installed: written
owner: none
score: 55.61
findings:
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Switch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Switch"]{0.6923, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `switch.vue:30`: Name "Switch" is reserved.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Switch · @headlessui/vue"] --> c["Switch · playground-vue"]
  p1["SwitchGroup"] --> c
  p2["SwitchLabel"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Switch · playground-vue: [0.93, 0.50] radius: 8, color: #1a7f37
    Switch · headlessui/vue: [0.63, 0.96]
    Tabs: [0.41, 0.50]
    SwitchRoot: [0.38, 0.95]
    SwitchInput: [0.37, 0.97]
    Switch · spark-ui/components: [0.35, 0.96]
    Toggle · fixture/feature-angular-host: [0.32, 0.97]
    Toggle · fixture/feature-webcomponents-host: [0.29, 0.97]
    A11ySwitch: [0.28, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Switch · @headlessui/vue](headlessui-vue-switch.md) | @headlessui/vue | Vue | 83.1 | Both have a switch that can carry a description, take focus and respond to keys, and have a checkbox that can be read-only. | Only this one has a button that can change a value and hold a value, and has text. Not found in this one: what it is for. |
| [Tabs](playground-vue-tabs.md) | playground-vue | Vue | 55.9 | Both have a button that can change a value and hold a value, have a switch that can carry a description, and have a checkbox that can be read-only. | Only Tabs has a tab list that can run in a set direction, has a tab that can respond to keys, and has a tab panel that can take focus. Not found in either: what it is for. |
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 82.4 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only SwitchRoot has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in this one: what it is for. |
| [SwitchInput](../rhodist-pilot-spark-web/spark-ui-components-switchinput.md) | @spark-ui/components | React | 84.3 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only SwitchInput has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in this one: what it is for. |
| [Switch · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-switch.md) | @spark-ui/components | React | 82.9 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only Switch · @spark-ui/components has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in either: what it is for. |
| [Toggle · @fixture/feature-angular-host](../rhodist-pilot-known-components/fixture-feature-angular-host-toggle.md) | @fixture/feature-angular-host | Angular | 96.2 | Both have a switch that can take focus, respond to keys, carry a label and show content. | Only this one has a button that can change a value and hold a value, and has a switch that can carry a description. Only Toggle · @fixture/feature-angular-host has a switch that can be disabled and change a value, and has text that can be hidden. Not found in this one: what it is for. |
| [Toggle · @fixture/feature-webcomponents-host](../rhodist-pilot-known-components/fixture-feature-webcomponents-host-toggle.md) | @fixture/feature-webcomponents-host | Web Components | 95.5 | Both have a switch that can take focus, respond to keys, carry a label and be pressed. | Only this one has a button that can change a value and hold a value, and has a switch that can carry a description. Only Toggle · @fixture/feature-webcomponents-host has a switch that can be disabled and change a value, and has text in a switch. Not found in this one: what it is for. |
| [A11ySwitch](../rhodist-pilot-spark-web/spark-a11yswitch.md) | spark | React | 59.7 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only A11ySwitch has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in this one: what it is for. |
