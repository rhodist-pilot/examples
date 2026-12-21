---
name: Tab
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/tabs/tabs.ts
framework: Vue
written or installed: written
owner: none
score: 84.92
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
very similar components:
  - TabsTrigger
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Tab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Tab"]{1.0000, 1.0000, 1.0000, 0.0714, 0.8000, 1.0000, 0.7078, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, disabled, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 452 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `tabs.ts:335`: Unexpected side effect in computed function.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Tab"] --> u0["SimpleTabs"]
  c --> u1["Tabs"]
  c --> u2["TabsInDialog"]
```

**Components built on Tab**

- [SimpleTabs](playground-vue-simpletabs.md)
- [Tabs](playground-vue-tabs.md)
- [TabsInDialog](playground-vue-tabsindialog.md)

## Similarity

```mermaid
quadrantChart
    title Tab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tab · headlessui/vue: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsTrigger · bits-ui: [0.75, 0.28]
    Tab · acme/react: [0.67, 0.12]
    TabsTab: [0.58, 0.45]
    Tabs.Trigger: [0.58, 0.48]
    TabsTrigger · radix-ui/react-tabs: [0.54, 0.39]
    Tab · spark: [0.53, 0.57]
    WaTab: [0.52, 0.35]
    SparkTab: [0.51, 0.53]
```

The most similar is TabsTrigger · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can respond to keys, take focus, show content and control another part. | Only TabsTrigger · bits-ui can appear only sometimes, has a tab that can react to focus, and has room for content in a tab. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can take focus, show content, control another part and be pressed. | Only this one has a tab that can respond to keys and be disabled. Only Tab · @acme/react has room for content in a tab. |
| [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) | @base-ui/react | React | 82.2 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can respond to keys, take focus and be disabled. Only TabsTab has a tab that can react to focus. |
| [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md) | @spark-ui/components | React | 83.8 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can respond to keys, take focus and be disabled. Only Tabs.Trigger can appear only sometimes, and has a tab that can react to focus. |
| [TabsTrigger · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabstrigger.md) | @radix-ui/react-tabs | React | 78.2 | Both are tabs. Both have a tab that can respond to keys, show content, control another part and be disabled. | Only this one has a tab that can take focus. Only TabsTrigger · @radix-ui/react-tabs has a tab that can react to focus, and has text that can react to focus and respond to keys. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can respond to keys, take focus and control another part. Only Tab · spark has room for content in a tab. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both are tabs. Both have a tab that can take focus, be disabled and be selected. | Only this one has a tab that can respond to keys, show content and control another part. Only WaTab has room for content in a tab. |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can respond to keys, take focus and show content. Only SparkTab has room for content in a tab. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
