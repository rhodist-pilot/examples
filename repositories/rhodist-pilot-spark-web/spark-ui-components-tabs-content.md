---
name: Tabs.Content
repository: rhodist-pilot/spark-web
source: packages/components/src/tabs/TabsContent.tsx
framework: React
written or installed: written
owner: none
score: 81.04
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - TabPane
  - TabsContent · @radix-ui/react-tabs
  - TabsContent · bits-ui
  - TabsPanel
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Tabs.Content

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tabs.Content
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Tabs.Content"]{1.0000, 0.8929, 0.6875, 0.7800, 0.1667, 0.9167, 0.8819, 1.0000, 0.2000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseTabs.Panel"] --> c["Tabs.Content"]
  c --> u0["A11yTabs"]
```

**Components built on Tabs.Content**

- [A11yTabs](spark-a11ytabs.md)

## Similarity

```mermaid
quadrantChart
    title Tabs.Content
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tabs.Content: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsPanel: [0.88, 0.58]
    TabsContent · radix-ui/react-tabs: [0.84, 0.48]
    TabsContent · bits-ui: [0.83, 0.31]
    TabPane: [0.82, 0.39]
    TabPanel · headlessui/vue: [0.57, 0.54]
    TabPanel · acme/react: [0.53, 0.18]
    TabPanel · fixture/feature-vue-compound: [0.52, 0.71]
    SandpackCodeEditor: [0.46, 0.29]
```

The most similar is TabsPanel. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 86.0 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | — |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only TabsContent · @radix-ui/react-tabs has room for content in a tab panel. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only TabsContent · bits-ui has room for content in a tab panel and room for content. |
| [TabPane](../react-component-tabs/rc-component-tabs-tabpane.md) | @rc-component/tabs | React | 74.5 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one can appear only sometimes. Only TabPane has room for content in a tab panel. |
| [TabPanel · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tabpanel.md) | @headlessui/vue | Vue | 83.6 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only this one has a tab panel that can show content. Not found in TabPanel · @headlessui/vue: what it is for and what it is made of. |
| [TabPanel · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can show content and carry a label. | Only this one has a tab panel that can take focus and be hidden. Only TabPanel · @acme/react has room for content in a tab panel. |
| [TabPanel · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tabpanel.md) | @fixture/feature-vue-compound | Vue | 93.4 | Both are tab panels. Both have a tab panel that can show content and be hidden. | Only this one can appear only sometimes, and has a tab panel that can take focus and carry a label. Only TabPanel · @fixture/feature-vue-compound has room for content in a tab panel. |
| [SandpackCodeEditor](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one has a tab panel that can show content, take focus and be hidden. |
