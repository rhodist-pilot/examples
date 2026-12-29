---
name: TabsContent
repository: rhodist-pilot/primitives
source: packages/react/tabs/src/tabs.tsx
framework: React
written or installed: written
owner: none
score: 79.62
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - TabPane
  - Tabs.Content
  - TabsContent · bits-ui
  - TabsPanel
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TabsContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TabsContent"]{1.0000, 1.0000, 0.8333, 0.1429, 0.7000, 0.6429, 0.9750, 1.0000, 1.0000, 0.3333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: value, \_\_scopeTabs, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 8 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Presence"] --> c["TabsContent"]
  p1["Primitive.div"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TabsContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsContent · radix-ui/react-tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsContent · bits-ui: [0.87, 0.33]
    TabPane: [0.87, 0.41]
    Tabs.Content: [0.84, 0.52]
    TabsPanel: [0.84, 0.61]
    TabPanel · acme/react: [0.58, 0.21]
    TabPanel · headlessui/vue: [0.57, 0.57]
    TabPanel · fixture/feature-vue-compound: [0.57, 0.73]
    WaTabPanel: [0.45, 0.43]
```

The most similar is TabsContent · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only TabsContent · bits-ui has room for content. |
| [TabPane](../react-component-tabs/rc-component-tabs-tabpane.md) | @rc-component/tabs | React | 74.5 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one can appear only sometimes. |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one has room for content in a tab panel. |
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 86.0 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one has room for content in a tab panel. |
| [TabPanel · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both have a tab panel that can show content and carry a label, and have room for content in a tab panel. | Only this one has a tab panel that can take focus and be hidden. |
| [TabPanel · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tabpanel.md) | @headlessui/vue | Vue | 83.6 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only this one has a tab panel that can show content. Not found in TabPanel · @headlessui/vue: what it is for and what it is made of. |
| [TabPanel · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tabpanel.md) | @fixture/feature-vue-compound | Vue | 93.4 | Both are tab panels. Both have a tab panel that can show content and be hidden, and have room for content in a tab panel. | Only this one can appear only sometimes, and has a tab panel that can take focus and carry a label. |
| [WaTabPanel](../rhodist-pilot-webawesome/awesome-me-webawesome-watabpanel.md) | @awesome.me/webawesome | Lit | 75.6 | Both are tab panels. Both can show content, have a tab panel that can be hidden, and have room for content in a tab panel. | Only this one has a tab panel that can show content, take focus and carry a label. |
