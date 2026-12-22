---
name: TabPanel
repository: rhodist-pilot/known-components
source: feature-vue-compound/src/Tabs/Tabs.ts
framework: Vue
written or installed: written
owner: none
score: 93.39
findings:
  - component description
  - edge case coverage
  - usage examples
  - visual regression baseline
very similar components: none
component version: 1.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TabPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["TabPanel"]{1.0000, 1.0000, 1.0000, 0.7500, 0.7400, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title TabPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabPanel · fixture/feature-vue-compound: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTabPanel: [0.62, 0.20]
    TabPane: [0.58, 0.18]
    TabsContent · radix-ui/react-tabs: [0.57, 0.27]
    TabsContent · bits-ui: [0.55, 0.10]
    Tabs.Content: [0.52, 0.29]
    TabsPanel: [0.52, 0.38]
    TabPanel · acme/react: [0.45, 0.03]
    TabPanel · headlessui/react: [0.27, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaTabPanel](../rhodist-pilot-webawesome/awesome-me-webawesome-watabpanel.md) | @awesome.me/webawesome | Lit | 75.6 | Both are tab panels. Both can show content, have a tab panel that can be hidden, and have room for content in a tab panel. | Only this one has a tab panel that can show content. |
| [TabPane](../react-component-tabs/rc-component-tabs-tabpane.md) | @rc-component/tabs | React | 74.5 | Both are tab panels. Both have a tab panel that can show content and be hidden, and have room for content in a tab panel. | Only TabPane has a tab panel that can take focus and carry a label. |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both have a tab panel that can show content and be hidden, and have room for content in a tab panel. | Only TabsContent · @radix-ui/react-tabs can appear only sometimes, and has a tab panel that can take focus and carry a label. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both have a tab panel that can show content and be hidden, and have room for content in a tab panel. | Only TabsContent · bits-ui can appear only sometimes, and has a tab panel that can take focus and carry a label. |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both are tab panels. Both have a tab panel that can show content and be hidden. | Only this one has room for content in a tab panel. Only Tabs.Content can appear only sometimes, and has a tab panel that can take focus and carry a label. |
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 86.0 | Both are tab panels. Both have a tab panel that can show content and be hidden. | Only this one has room for content in a tab panel. Only TabsPanel can appear only sometimes, and has a tab panel that can take focus and carry a label. |
| [TabPanel · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both have a tab panel that can show content, and have room for content in a tab panel. | Only this one has a tab panel that can be hidden. Only TabPanel · @acme/react can appear only sometimes, and has a tab panel that can carry a label. |
| [TabPanel · @headlessui/react](../rhodist-pilot-headlessui/headlessui-react-tabpanel.md) | @headlessui/react | React | 78.9 | Both have a tab panel that can show content. | Only this one has a tab panel that can be hidden. Only TabPanel · @headlessui/react can appear only sometimes. Not found in TabPanel · @headlessui/react: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
