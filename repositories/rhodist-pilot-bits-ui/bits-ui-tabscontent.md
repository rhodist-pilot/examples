---
name: TabsContent
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/tabs/components/tabs-content.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.66
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - TabPane
  - Tabs.Content
  - TabsContent · @radix-ui/react-tabs
  - TabsPanel
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TabsContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TabsContent"]{1.0000, 1.0000, 0.7333, 0.1191, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, id, ref, tabindex. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title TabsContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsContent · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsContent · radix-ui/react-tabs: [0.87, 0.67]
    TabPane: [0.85, 0.58]
    Tabs.Content: [0.83, 0.69]
    TabsPanel: [0.83, 0.77]
    TabPanel · headlessui/vue: [0.57, 0.73]
    TabPanel · acme/react: [0.56, 0.37]
    TabPanel · fixture/feature-vue-compound: [0.55, 0.90]
    WaTabPanel: [0.44, 0.60]
```

The most similar is TabsContent · @radix-ui/react-tabs. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one has room for content. |
| [TabPane](../react-component-tabs/rc-component-tabs-tabpane.md) | @rc-component/tabs | React | 74.5 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one can appear only sometimes, and has room for content. |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one has room for content in a tab panel and room for content. |
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 86.0 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one has room for content in a tab panel and room for content. |
| [TabPanel · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tabpanel.md) | @headlessui/vue | Vue | 83.6 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only this one has a tab panel that can show content. Not found in TabPanel · @headlessui/vue: what it is for and what it is made of. |
| [TabPanel · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both have a tab panel that can show content and carry a label, and have room for content in a tab panel. | Only this one has a tab panel that can take focus and be hidden, and has room for content. |
| [TabPanel · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tabpanel.md) | @fixture/feature-vue-compound | Vue | 93.4 | Both are tab panels. Both have a tab panel that can show content and be hidden, and have room for content in a tab panel. | Only this one can appear only sometimes, and has a tab panel that can take focus and carry a label. |
| [WaTabPanel](../rhodist-pilot-webawesome/awesome-me-webawesome-watabpanel.md) | @awesome.me/webawesome | Lit | 75.6 | Both are tab panels. Both can show content, have a tab panel that can be hidden, and have room for content in a tab panel. | Only this one has a tab panel that can show content, take focus and carry a label. |
