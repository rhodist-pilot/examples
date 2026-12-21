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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, static, unmount, id, tabIndex. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 452 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `tabs.ts:511`: Unexpected side effect in computed function.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 29122 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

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
    TabsPanel: [0.57, 0.52]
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
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 85.0 | Both can appear only sometimes, and have a tab panel that can take focus, be hidden and carry a label. | Only TabsPanel has a tab panel that can show content. Not found in this one: what it is for and what it is made of. |
| [TabPane](../react-component-tabs/rc-component-tabs-tabpane.md) | @rc-component/tabs | React | 74.5 | Both can show content, and have a tab panel that can take focus, be hidden and carry a label. | Only this one can appear only sometimes. Only TabPane has a tab panel that can show content. Not found in this one: what it is for and what it is made of. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one can show content, and has a tab panel that can take focus and be hidden. Not found in this one: what it is for and what it is made of. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one can show content, and has a tab panel that can take focus and be hidden. Not found in this one: what it is for and what it is made of. |
| [SandpackCodeViewer](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one can show content, and has a tab panel that can take focus and be hidden. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
