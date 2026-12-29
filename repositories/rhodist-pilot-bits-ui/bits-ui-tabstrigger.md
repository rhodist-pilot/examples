---
name: TabsTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/tabs/components/tabs-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 71.66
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
  - Tab
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TabsTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TabsTrigger"]{1.0000, 1.0000, 0.7500, 0.1531, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: child, children, id, type, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title TabsTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsTrigger · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Tab · headlessui/vue: [0.75, 0.72]
    Tab · acme/react: [0.64, 0.34]
    Tabs.Trigger: [0.62, 0.70]
    TabsTrigger · radix-ui/react-tabs: [0.61, 0.63]
    TabsTab: [0.61, 0.70]
    Tab · spark: [0.52, 0.79]
    Tab · material3: [0.51, 0.73]
    WaTab: [0.51, 0.57]
```

The most similar is Tab · @headlessui/vue. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can respond to keys, take focus, show content and control another part. | Only this one can appear only sometimes, has a tab that can react to focus, and has room for content in a tab. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can take focus, show content, control another part and be pressed. | Only this one has a tab that can react to focus, respond to keys and be disabled. |
| [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md) | @spark-ui/components | React | 83.8 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab that can respond to keys, take focus and be disabled. |
| [TabsTrigger · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabstrigger.md) | @radix-ui/react-tabs | React | 79.5 | Both are tabs. Both have a tab that can react to focus, respond to keys, show content and control another part. | Only this one has a tab that can take focus, and has room for content in a tab. Only TabsTrigger · @radix-ui/react-tabs has text that can react to focus, respond to keys and take focus. |
| [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) | @base-ui/react | React | 83.7 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab that can respond to keys, take focus and be disabled. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have room for content in a tab. | Only this one has a tab that can react to focus, respond to keys and take focus. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have room for content in a tab. | Only this one has a tab that can react to focus, respond to keys and take focus. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both are tabs. Both have a tab that can take focus, be disabled and be selected, and have room for content in a tab. | Only this one has a tab that can react to focus, respond to keys and show content. |
