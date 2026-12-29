---
name: TabPanel
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/tabs/tabs.ts
framework: Vue
written or installed: written
owner: none
score: 83.62
findings:
  - component description
  - edge case coverage
  - input documentation
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TabPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabPanel"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7400, 1.0000, 0.7078, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, static, unmount, id, tabIndex. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 452 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `tabs.ts:511`: Unexpected side effect in computed function.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 29.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Hidden"] --> c["TabPanel"]
  c --> u0["SimpleTabs"]
  c --> u1["Tabs"]
  c --> u2["TabsInDialog"]
```

**Components built on TabPanel**

- [SimpleTabs](playground-vue-simpletabs.md)
- [Tabs](playground-vue-tabs.md)
- [TabsInDialog](playground-vue-tabsindialog.md)

## Similarity

```mermaid
quadrantChart
    title TabPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs.Content: [0.57, 0.46]
    TabsContent · bits-ui: [0.57, 0.27]
    TabsContent · radix-ui/react-tabs: [0.57, 0.43]
    TabsPanel: [0.57, 0.54]
    TabPane: [0.55, 0.35]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.24, 0.24]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.24, 0.24]
    SandpackCodeViewer: [0.24, 0.18]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only Tabs.Content has a tab panel that can show content. Not found in this one: what it is for and what it is made of. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only TabsContent · bits-ui has a tab panel that can show content. Not found in this one: what it is for and what it is made of. |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only TabsContent · @radix-ui/react-tabs has a tab panel that can show content. Not found in this one: what it is for and what it is made of. |
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 86.0 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only TabsPanel has a tab panel that can show content. Not found in this one: what it is for and what it is made of. |
| [TabPane](../react-component-tabs/rc-component-tabs-tabpane.md) | @rc-component/tabs | React | 74.5 | Both can show content, and have a tab panel that can take focus, be hidden and carry a label. | Only this one can appear only sometimes. Only TabPane has a tab panel that can show content. Not found in this one: what it is for and what it is made of. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one can show content, and has a tab panel that can take focus and be hidden. Not found in this one: what it is for and what it is made of. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one can show content, and has a tab panel that can take focus and be hidden. Not found in this one: what it is for and what it is made of. |
| [SandpackCodeViewer](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one can show content, and has a tab panel that can take focus and be hidden. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
