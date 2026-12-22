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
rhodist version: source-28849daf2d67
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

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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
