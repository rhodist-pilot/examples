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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `tabs.vue:74`: Name "Switch" is reserved.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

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
    SwitchRoot: [0.30, 0.92]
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
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 81.2 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only SwitchRoot has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in this one: what it is for. |
| [SwitchInput](../rhodist-pilot-spark-web/spark-ui-components-switchinput.md) | @spark-ui/components | React | 84.3 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only SwitchInput has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in this one: what it is for. |
| [Switch · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-switch.md) | @spark-ui/components | React | 82.9 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Only Switch · @spark-ui/components has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in either: what it is for. |
| [NzTabs](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabs.md) | ng-zorro-antd | Angular | 71.8 | Both have a tab list that can show content, and have a tab that can take focus, show content and control another part. | Only this one has a button that can change a value and hold a value, and has a switch that can carry a description. Only NzTabs has a button that can be hidden and react to hover, and has a list item that can be pressed. Not found in either: what it is for. |
