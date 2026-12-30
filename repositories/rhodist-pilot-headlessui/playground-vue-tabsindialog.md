---
name: TabsInDialog
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/combinations/tabs-in-dialog.vue
framework: Vue
written or installed: written
owner: none
score: 55.19
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components:
  - SimpleTabs
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TabsInDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsInDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TabsInDialog"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.0000, 0.7500, 1.0000}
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

- **Translatable text.** The component has 7 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Dialog"] --> c["TabsInDialog"]
  p1["DialogOverlay"] --> c
  p2["Tab"] --> c
  p3["TabGroup"] --> c
  p4["TabList"] --> c
  p5["TabPanel"] --> c
  p6["TabPanels"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TabsInDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsInDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    SimpleTabs: [0.77, 0.56]
    Tabs: [0.44, 0.51]
    NzTabs: [0.38, 0.78]
    Tab: [0.34, 0.97]
    TabsTrigger: [0.32, 0.77]
    A11yTabs: [0.26, 0.49]
    NButton: [0.26, 0.75]
    XButton: [0.26, 0.75]
```

The most similar is SimpleTabs. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SimpleTabs](playground-vue-simpletabs.md) | playground-vue | Vue | 58.9 | Both are buttons. Both have a tab list that can run in a set direction and show content, have a tab that can respond to keys, and have a tab panel that can take focus. | Only this one can hold focus until dismissed, carry a description and appear elsewhere on the page. |
| [Tabs](playground-vue-tabs.md) | playground-vue | Vue | 55.9 | Both have a tab list that can run in a set direction and show content, have a tab that can respond to keys, and have a tab panel that can take focus. | Only this one can hold focus until dismissed and appear elsewhere on the page, and has a button. Only Tabs has a button that can change a value and hold a value, and has a checkbox that can be read-only. Not found in Tabs: what it is for. |
| [NzTabs](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabs.md) | ng-zorro-antd | Angular | 71.8 | Both have a tab list that can show content, and have a tab that can take focus, show content and control another part. | Only this one has a tab list that can run in a set direction, and has a tab panel that can take focus and be hidden. Only NzTabs has a button that can react to hover and take focus, and has a button in a tab. Not found in NzTabs: what it is for. |
| [Tab](headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both have a tab that can respond to keys, take focus, show content and control another part. | This one is a button and Tab is a tab. Only this one has a tab list that can run in a set direction and show content, and has a tab panel that can take focus. |
| [TabsTrigger](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both have a tab that can respond to keys, take focus, show content and control another part. | This one is a button and TabsTrigger is a tab. Only this one has a tab list that can run in a set direction and show content, and has a tab panel that can take focus. Only TabsTrigger has a tab that can react to focus, and has room for content in a tab. |
| [A11yTabs](../rhodist-pilot-spark-web/spark-a11ytabs.md) | spark | React | 54.6 | Both have a tab panel that can take focus and be hidden, and have a tab that can show content and control another part. | This one is a button and A11yTabs is a region. Only this one has a tab list that can run in a set direction and show content, and has a tab that can respond to keys. Only A11yTabs has a tab that can react to focus, and has a button that can announce changes and show that it is busy. |
| [NButton](../rhodist-pilot-naive-ui/naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both are buttons. Both can respond to keys, be disabled and be hidden, and have a button that can be pressed. | Only this one has a tab list that can run in a set direction, has a tab that can respond to keys, and has a tab panel that can take focus. Only NButton can work in a form, and has a button that can react to focus and respond to keys. |
| [XButton](../rhodist-pilot-naive-ui/naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both are buttons. Both can respond to keys, be disabled and be hidden, and have a button that can be pressed. | Only this one has a tab list that can run in a set direction, has a tab that can respond to keys, and has a tab panel that can take focus. Only XButton can work in a form, and has a button that can react to focus and respond to keys. |
