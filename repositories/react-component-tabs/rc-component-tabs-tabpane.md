---
name: TabPane
repository: react-component/tabs
source: es/TabPanelList/TabPane.js
framework: React
written or installed: installed
author: yiminghe@gmail.com
score: 74.45
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - tree shakability
very similar components:
  - Tabs.Content
  - TabsContent · @radix-ui/react-tabs
  - TabsContent · bits-ui
  - TabsPanel
component version: 2.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TabPane

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabPane
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabPane"]{1.0000, 1.0000, 0.6786, 0.0000, 0.4524, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tab, className, style, disabled, children, forceRender, closable, closeIcon, icon, prefixCls, tabKey, id, animated, active, destroyOnHidden. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 15 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.4 KB of code from outside its repository, most of it from clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: tab (slot), closeIcon (slot), icon (slot). _Effort: large._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title TabPane
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabPane: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsContent · radix-ui/react-tabs: [0.87, 0.59]
    TabsContent · bits-ui: [0.85, 0.42]
    Tabs.Content: [0.82, 0.61]
    TabsPanel: [0.82, 0.68]
    TabPanel · fixture/feature-vue-compound: [0.58, 0.82]
    TabPanel · acme/react: [0.56, 0.29]
    TabPanel · headlessui/vue: [0.55, 0.65]
    WaTabPanel: [0.46, 0.52]
```

The most similar is TabsContent · @radix-ui/react-tabs. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only TabsContent · @radix-ui/react-tabs can appear only sometimes. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only TabsContent · bits-ui can appear only sometimes, and has room for content. |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one has room for content in a tab panel. Only Tabs.Content can appear only sometimes. |
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 85.0 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one has room for content in a tab panel. Only TabsPanel can appear only sometimes. |
| [TabPanel · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tabpanel.md) | @fixture/feature-vue-compound | Vue | 93.4 | Both are tab panels. Both have a tab panel that can show content and be hidden, and have room for content in a tab panel. | Only this one has a tab panel that can take focus and carry a label. |
| [TabPanel · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both have a tab panel that can show content and carry a label, and have room for content in a tab panel. | Only this one has a tab panel that can take focus and be hidden. Only TabPanel · @acme/react can appear only sometimes. |
| [TabPanel · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tabpanel.md) | @headlessui/vue | Vue | 83.6 | Both can show content, and have a tab panel that can take focus, be hidden and carry a label. | Only this one has a tab panel that can show content. Only TabPanel · @headlessui/vue can appear only sometimes. Not found in TabPanel · @headlessui/vue: what it is for and what it is made of. |
| [WaTabPanel](../rhodist-pilot-webawesome/awesome-me-webawesome-watabpanel.md) | @awesome.me/webawesome | Lit | 75.6 | Both are tab panels. Both can show content, have a tab panel that can be hidden, and have room for content in a tab panel. | Only this one has a tab panel that can show content, take focus and carry a label. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
