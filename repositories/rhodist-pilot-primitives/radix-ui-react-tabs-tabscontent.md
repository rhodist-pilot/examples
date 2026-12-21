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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, \_\_scopeTabs, children. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 8 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    TabsPanel: [0.84, 0.59]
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
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 85.0 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one has room for content in a tab panel. |
| [TabPanel · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both have a tab panel that can show content and carry a label, and have room for content in a tab panel. | Only this one has a tab panel that can take focus and be hidden. |
| [TabPanel · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tabpanel.md) | @headlessui/vue | Vue | 83.6 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only this one has a tab panel that can show content. Not found in TabPanel · @headlessui/vue: what it is for and what it is made of. |
| [TabPanel · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tabpanel.md) | @fixture/feature-vue-compound | Vue | 93.4 | Both are tab panels. Both have a tab panel that can show content and be hidden, and have room for content in a tab panel. | Only this one can appear only sometimes, and has a tab panel that can take focus and carry a label. |
| [WaTabPanel](../rhodist-pilot-webawesome/awesome-me-webawesome-watabpanel.md) | @awesome.me/webawesome | Lit | 75.6 | Both are tab panels. Both can show content, have a tab panel that can be hidden, and have room for content in a tab panel. | Only this one has a tab panel that can show content, take focus and carry a label. |
