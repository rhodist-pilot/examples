---
name: SimpleTabs
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/tabs/simple-tabs.vue
framework: Vue
written or installed: written
owner: none
score: 58.94
findings:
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
very similar components:
  - TabsInDialog
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SimpleTabs

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SimpleTabs
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SimpleTabs"]{1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.5334, 0.0000, 0.7500, 1.0000}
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

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Tab"] --> c["SimpleTabs"]
  p1["TabGroup"] --> c
  p2["TabList"] --> c
  p3["TabPanel"] --> c
  p4["TabPanels"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SimpleTabs
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SimpleTabs: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsInDialog: [0.77, 0.44]
    Tabs: [0.42, 0.45]
    Tab · headlessui/vue: [0.39, 0.93]
    NzTabs: [0.36, 0.72]
    TabsTrigger · bits-ui: [0.36, 0.71]
    TabsTrigger · radix-ui/react-tabs: [0.30, 0.84]
    A11yTabs: [0.28, 0.43]
    Tab · acme/react: [0.28, 0.55]
```

The most similar is TabsInDialog. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsInDialog](playground-vue-tabsindialog.md) | playground-vue | Vue | 55.2 | Both are buttons. Both have a tab list that can run in a set direction and show content, have a tab that can respond to keys, and have a tab panel that can take focus. | Only TabsInDialog can hold focus until dismissed, carry a description and appear elsewhere on the page. |
| [Tabs](playground-vue-tabs.md) | playground-vue | Vue | 55.9 | Both have a tab list that can run in a set direction and show content, have a tab that can respond to keys, and have a tab panel that can take focus. | Only Tabs has a button that can change a value and hold a value, and has a switch that can carry a description. Not found in Tabs: what it is for. |
| [Tab · @headlessui/vue](headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both have a tab that can respond to keys, take focus, show content and control another part. | This one is a button and Tab · @headlessui/vue is a tab. Only this one has a tab list that can run in a set direction and show content, and has a tab panel that can take focus. |
| [NzTabs](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabs.md) | ng-zorro-antd | Angular | 71.8 | Both have a tab list that can show content, and have a tab that can take focus, show content and control another part. | Only this one has a tab list that can run in a set direction, and has a tab panel that can take focus and be hidden. Only NzTabs has a button that can be hidden and react to hover, and has a list item that can be pressed. Not found in NzTabs: what it is for. |
| [TabsTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both have a tab that can respond to keys, take focus, show content and control another part. | This one is a button and TabsTrigger · bits-ui is a tab. Only this one has a tab list that can run in a set direction and show content, and has a tab panel that can take focus. Only TabsTrigger · bits-ui has a tab that can react to focus, and has room for content in a tab and room for content. |
| [TabsTrigger · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabstrigger.md) | @radix-ui/react-tabs | React | 79.5 | Both have a tab that can respond to keys, show content, control another part and be disabled. | This one is a button and TabsTrigger · @radix-ui/react-tabs is a tab. Only this one has a tab list that can run in a set direction and show content, and has a tab panel that can take focus. Only TabsTrigger · @radix-ui/react-tabs has a tab that can react to focus, and has text that can react to focus and respond to keys. |
| [A11yTabs](../rhodist-pilot-spark-web/spark-a11ytabs.md) | spark | React | 54.6 | Both have a tab panel that can take focus and be hidden, and have a tab that can show content and control another part. | This one is a button and A11yTabs is a region. Only this one has a tab list that can run in a set direction and show content, and has a tab that can respond to keys. Only A11yTabs has a tab that can react to focus, has a tab panel that can show content, and has a button that can announce changes. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both have a tab that can take focus, show content, control another part and be pressed. | This one is a button and Tab · @acme/react is a tab. Only this one has a tab list that can run in a set direction, has a tab that can respond to keys, and has a tab panel that can take focus. Only Tab · @acme/react has room for content in a tab. |
