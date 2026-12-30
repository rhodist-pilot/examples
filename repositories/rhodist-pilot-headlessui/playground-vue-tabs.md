---
name: Tabs
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/tabs/tabs.vue
framework: Vue
written or installed: written
owner: none
score: 55.89
findings:
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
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
rhodist version: source-253f0ffe9790
---

# Tabs

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tabs
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Tabs"]{0.7895, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.4000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `tabs.vue:74`: Name "Switch" is reserved.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Switch"] --> c["Tabs"]
  p1["SwitchGroup"] --> c
  p2["SwitchLabel"] --> c
  p3["Tab"] --> c
  p4["TabGroup"] --> c
  p5["TabList"] --> c
  p6["TabPanel"] --> c
  p7["TabPanels"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Tabs
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsInDialog: [0.44, 0.49]
    SimpleTabs: [0.42, 0.55]
    Switch · playground-vue: [0.41, 0.50]
    Switch · headlessui/vue: [0.35, 0.95]
    SwitchRoot: [0.30, 0.94]
    SwitchInput: [0.29, 0.97]
    Switch · spark-ui/components: [0.28, 0.95]
    NzTabs: [0.23, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsInDialog](playground-vue-tabsindialog.md) | playground-vue | Vue | 55.2 | Both have a tab list that can run in a set direction and show content, have a tab that can respond to keys, and have a tab panel that can take focus. | Only this one has a button that can change a value and hold a value, and has a checkbox that can be read-only. Only TabsInDialog can hold focus until dismissed and appear elsewhere on the page, and has a button. Not found in this one: what it is for. |
| [SimpleTabs](playground-vue-simpletabs.md) | playground-vue | Vue | 58.9 | Both have a tab list that can run in a set direction and show content, have a tab that can respond to keys, and have a tab panel that can take focus. | Only this one has a button that can change a value and hold a value, and has a switch that can carry a description. Not found in this one: what it is for. |
| [Switch · playground-vue](playground-vue-switch.md) | playground-vue | Vue | 55.6 | Both have a button that can change a value and hold a value, have a switch that can carry a description, and have a checkbox that can be read-only. | Only this one has a tab list that can run in a set direction, has a tab that can respond to keys, and has a tab panel that can take focus. Not found in either: what it is for. |
| [Switch · @headlessui/vue](headlessui-vue-switch.md) | @headlessui/vue | Vue | 83.1 | Both have a switch that can carry a description, take focus and respond to keys, and have a checkbox that can be read-only. | Only this one has a button that can change a value and hold a value, and has a tab list that can run in a set direction. Not found in this one: what it is for. |
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 82.4 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only SwitchRoot has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in this one: what it is for. |
| [SwitchInput](../rhodist-pilot-spark-web/spark-ui-components-switchinput.md) | @spark-ui/components | React | 84.3 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only SwitchInput has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in this one: what it is for. |
| [Switch · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-switch.md) | @spark-ui/components | React | 82.9 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only Switch · @spark-ui/components has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in either: what it is for. |
| [NzTabs](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabs.md) | ng-zorro-antd | Angular | 71.8 | Both have a tab list that can show content, and have a tab that can take focus, show content and control another part. | Only this one has a button that can change a value and hold a value, and has a switch that can carry a description. Only NzTabs has a button that can be hidden and react to hover, and has a list item that can be pressed. Not found in either: what it is for. |
