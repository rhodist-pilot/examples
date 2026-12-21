---
name: TabsTrigger
repository: rhodist-pilot/primitives
source: packages/react/tabs/src/tabs.tsx
framework: React
written or installed: written
owner: none
score: 78.18
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# TabsTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabsTrigger"]{1.0000, 1.0000, 0.7500, 0.0714, 0.7692, 0.6429, 0.9750, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, \_\_scopeTabs, disabled. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 8 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    TabsTrigger · bits-ui: [0.61, 0.39]
    Tab · headlessui/vue: [0.54, 0.61]
    Tabs.Trigger: [0.50, 0.59]
    TabsTab: [0.49, 0.57]
    Tab · acme/react: [0.42, 0.23]
    Tab · spark: [0.38, 0.68]
    Tab · material3: [0.37, 0.62]
    SparkTab: [0.36, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can react to focus, respond to keys, show content and control another part. | Only this one has text that can react to focus, respond to keys and take focus. Only TabsTrigger · bits-ui has a tab that can take focus, and has room for content in a tab. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can respond to keys, show content, control another part and be disabled. | Only this one has a tab that can react to focus, and has text that can react to focus and respond to keys. Only Tab · @headlessui/vue has a tab that can take focus. |
| [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md) | @spark-ui/components | React | 83.8 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab that can respond to keys and be disabled, and has text that can react to focus. Only Tabs.Trigger has a tab. |
| [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) | @base-ui/react | React | 82.2 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab that can respond to keys and be disabled, and has text that can react to focus. Only TabsTab has a tab. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can react to focus, respond to keys and be disabled. Only Tab · @acme/react has a tab that can take focus, and has room for content in a tab. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can react to focus, respond to keys and control another part. Only Tab · spark has room for content in a tab and a tab. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can react to focus, respond to keys and show content. Only Tab · material3 has room for content in a tab and a tab. |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has a tab that can react to focus, respond to keys and show content. Only SparkTab has room for content in a tab and a tab. |
