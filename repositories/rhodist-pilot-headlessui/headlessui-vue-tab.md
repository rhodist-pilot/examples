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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, disabled, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 452 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `tabs.ts:335`: Unexpected side effect in computed function.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
    TabsTab: [0.58, 0.48]
    Tabs.Trigger: [0.58, 0.48]
    TabsTrigger · radix-ui/react-tabs: [0.54, 0.41]
    Tab · spark: [0.53, 0.57]
    WaTab: [0.52, 0.35]
    SparkTab: [0.51, 0.53]
```

The most similar is TabsTrigger · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can respond to keys, take focus, show content and control another part. | Only TabsTrigger · bits-ui can appear only sometimes, has a tab that can react to focus, and has room for content in a tab. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can take focus, show content, control another part and be pressed. | Only this one has a tab that can respond to keys and be disabled. Only Tab · @acme/react has room for content in a tab. |
| [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) | @base-ui/react | React | 83.7 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can respond to keys, take focus and be disabled. Only TabsTab has a tab that can react to focus. |
| [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md) | @spark-ui/components | React | 83.8 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can respond to keys, take focus and be disabled. Only Tabs.Trigger can appear only sometimes, and has a tab that can react to focus. |
| [TabsTrigger · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabstrigger.md) | @radix-ui/react-tabs | React | 79.5 | Both are tabs. Both have a tab that can respond to keys, show content, control another part and be disabled. | Only this one has a tab that can take focus. Only TabsTrigger · @radix-ui/react-tabs has a tab that can react to focus, and has text that can react to focus and respond to keys. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can respond to keys, take focus and control another part. Only Tab · spark has room for content in a tab. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both are tabs. Both have a tab that can take focus, be disabled and be selected. | Only this one has a tab that can respond to keys, show content and control another part. Only WaTab has room for content in a tab. |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can respond to keys, take focus and show content. Only SparkTab has room for content in a tab. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
