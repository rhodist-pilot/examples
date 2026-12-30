---
name: TabsTrigger
repository: rhodist-pilot/primitives
source: packages/react/tabs/src/tabs.tsx
framework: React
written or installed: written
owner: none
score: 79.53
findings:
  - component description
  - controlled uncontrolled support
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
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TabsTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabsTrigger"]{1.0000, 1.0000, 0.7500, 0.0714, 0.7692, 0.6429, 0.9750, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, \_\_scopeTabs, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 8 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.button"] --> c["TabsTrigger"]
  p1["RovingFocusGroup.Item"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TabsTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsTrigger · radix-ui/react-tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsTrigger · bits-ui: [0.61, 0.37]
    Tab · headlessui/vue: [0.54, 0.59]
    Tabs.Trigger: [0.50, 0.59]
    TabsTab: [0.49, 0.57]
    Tab · acme/react: [0.42, 0.21]
    Tab · spark: [0.38, 0.66]
    Tab · material3: [0.37, 0.60]
    SparkTab: [0.36, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can react to focus, respond to keys, show content and control another part. | Only this one has text that can react to focus, respond to keys and take focus. Only TabsTrigger · bits-ui has a tab that can take focus, and has room for content in a tab. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can respond to keys, show content, control another part and be disabled. | Only this one has a tab that can react to focus, and has text that can react to focus and respond to keys. Only Tab · @headlessui/vue has a tab that can take focus. |
| [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md) | @spark-ui/components | React | 85.2 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab that can respond to keys and be disabled, and has text that can react to focus. Only Tabs.Trigger has a tab. |
| [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) | @base-ui/react | React | 83.7 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab that can respond to keys and be disabled, and has text that can react to focus. Only TabsTab has a tab. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can react to focus, respond to keys and be disabled. Only Tab · @acme/react has a tab that can take focus, and has room for content in a tab. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can react to focus, respond to keys and control another part. Only Tab · spark has room for content in a tab and a tab. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can react to focus, respond to keys and show content. Only Tab · material3 has room for content in a tab and a tab. |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can react to focus, respond to keys and show content. Only SparkTab has room for content in a tab and a tab. |
