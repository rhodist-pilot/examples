---
name: TabsPanel
repository: mui/base-ui
source: tabs/panel/TabsPanel.mjs
framework: React
written or installed: installed
author: MUI Team
score: 85.04
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components:
  - TabPane
  - Tabs.Content
  - TabsContent · @radix-ui/react-tabs
  - TabsContent · bits-ui
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TabsPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TabsPanel"]{1.0000, 1.0000, 0.8500, 0.5714, 0.8572, 0.9167, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 21873 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `TabsPanel.mjs:28`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `TabsPanel.mjs:30`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `TabsPanel.mjs:32`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["TabsPanel"] --> u0["Tabs.Content"]
```

**Components built on TabsPanel**

- [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md)

## Similarity

```mermaid
quadrantChart
    title TabsPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs.Content: [0.88, 0.43]
    TabsContent · radix-ui/react-tabs: [0.84, 0.41]
    TabsContent · bits-ui: [0.83, 0.24]
    TabPane: [0.82, 0.32]
    TabPanel · headlessui/vue: [0.57, 0.48]
    TabPanel · acme/react: [0.53, 0.12]
    TabPanel · fixture/feature-vue-compound: [0.52, 0.64]
    SandpackCodeEditor: [0.46, 0.22]
```

The most similar is Tabs.Content. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | — |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only TabsContent · @radix-ui/react-tabs has room for content in a tab panel. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only TabsContent · bits-ui has room for content in a tab panel and room for content. |
| [TabPane](../react-component-tabs/rc-component-tabs-tabpane.md) | @rc-component/tabs | React | 74.5 | Both are tab panels. Both have a tab panel that can show content, take focus, be hidden and carry a label. | Only this one can appear only sometimes. Only TabPane has room for content in a tab panel. |
| [TabPanel · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tabpanel.md) | @headlessui/vue | Vue | 83.6 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only this one has a tab panel that can show content. Not found in TabPanel · @headlessui/vue: what it is for and what it is made of. |
| [TabPanel · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can show content and carry a label. | Only this one has a tab panel that can take focus and be hidden. Only TabPanel · @acme/react has room for content in a tab panel. |
| [TabPanel · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tabpanel.md) | @fixture/feature-vue-compound | Vue | 93.4 | Both are tab panels. Both have a tab panel that can show content and be hidden. | Only this one can appear only sometimes, and has a tab panel that can take focus and carry a label. Only TabPanel · @fixture/feature-vue-compound has room for content in a tab panel. |
| [SandpackCodeEditor](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one has a tab panel that can show content, take focus and be hidden. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
