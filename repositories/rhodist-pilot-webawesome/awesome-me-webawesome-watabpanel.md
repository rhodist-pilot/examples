---
name: WaTabPanel
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/tab-panel/tab-panel.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.6
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - no known vulnerabilities
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaTabPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaTabPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaTabPanel"]{1.0000, 1.0000, 0.7333, 0.1905, 0.7000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: role. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: name, role. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaTabPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaTabPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    TabPanel · fixture/feature-vue-compound: [0.62, 0.80]
    TabPane: [0.46, 0.48]
    TabsContent · radix-ui/react-tabs: [0.45, 0.57]
    TabsContent · bits-ui: [0.44, 0.40]
    Tabs.Content: [0.40, 0.59]
    TabsPanel: [0.40, 0.67]
    TabPanel · acme/react: [0.30, 0.28]
    SandpackCodeEditor: [0.25, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabPanel · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tabpanel.md) | @fixture/feature-vue-compound | Vue | 93.4 | Both are tab panels. Both can show content, have a tab panel that can be hidden, and have room for content in a tab panel. | Only TabPanel · @fixture/feature-vue-compound has a tab panel that can show content. |
| [TabPane](../react-component-tabs/rc-component-tabs-tabpane.md) | @rc-component/tabs | React | 74.5 | Both are tab panels. Both can show content, have a tab panel that can be hidden, and have room for content in a tab panel. | Only TabPane has a tab panel that can show content, take focus and carry a label. |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both can show content, have a tab panel that can be hidden, and have room for content in a tab panel. | Only TabsContent · @radix-ui/react-tabs has a tab panel that can show content, take focus and carry a label. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both can show content, have a tab panel that can be hidden, and have room for content in a tab panel. | Only TabsContent · bits-ui has a tab panel that can show content, take focus and carry a label. |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both are tab panels. Both can show content, and have a tab panel that can be hidden. | Only this one has room for content in a tab panel. Only Tabs.Content has a tab panel that can show content, take focus and carry a label. |
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 86.0 | Both are tab panels. Both can show content, and have a tab panel that can be hidden. | Only this one has room for content in a tab panel. Only TabsPanel has a tab panel that can show content, take focus and carry a label. |
| [TabPanel · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both can show content, and have room for content in a tab panel and a tab panel. | Only this one has a tab panel that can be hidden. Only TabPanel · @acme/react can appear only sometimes, and has a tab panel that can show content and carry a label. |
| [SandpackCodeEditor](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both are tab panels. Both have a tab panel. | Only this one can show content, has a tab panel that can be hidden, and has room for content in a tab panel. Only SandpackCodeEditor can appear only sometimes, and has a tab panel that can carry a label. |
