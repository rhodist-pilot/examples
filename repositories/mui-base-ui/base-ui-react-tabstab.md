---
name: TabsTab
repository: mui/base-ui
source: tabs/tab/TabsTab.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.16
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components:
  - Tabs.Trigger
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TabsTab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsTab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TabsTab"]{1.0000, 1.0000, 0.7619, 0.4898, 0.8572, 0.7917, 1.0000, 0.3333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `TabsTab.mjs:28`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `TabsTab.mjs:30`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `TabsTab.mjs:34`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 31237 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["TabsTab"] --> u0["Tabs.Trigger"]
```

**Components built on TabsTab**

- [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md)

## Similarity

```mermaid
quadrantChart
    title TabsTab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsTab: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs.Trigger: [0.87, 0.53]
    Tab · acme/react: [0.63, 0.16]
    TabsTrigger · bits-ui: [0.61, 0.33]
    Tab · headlessui/vue: [0.58, 0.55]
    TabsTrigger · radix-ui/react-tabs: [0.49, 0.43]
    CatalogTab: [0.47, 0.16]
    Tab · spark: [0.46, 0.62]
    SparkTab: [0.45, 0.58]
```

The most similar is Tabs.Trigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md) | @spark-ui/components | React | 83.8 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only Tabs.Trigger can appear only sometimes. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can react to focus. Only Tab · @acme/react has a tab that can take focus, and has room for content in a tab. |
| [TabsTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only TabsTrigger · bits-ui has a tab that can respond to keys, take focus and be disabled. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can react to focus. Only Tab · @headlessui/vue has a tab that can respond to keys, take focus and be disabled. |
| [TabsTrigger · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabstrigger.md) | @radix-ui/react-tabs | React | 78.2 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab. Only TabsTrigger · @radix-ui/react-tabs has a tab that can respond to keys and be disabled, and has text that can react to focus. |
| [CatalogTab](../rhodist-pilot-spark-android/spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus, show content and control another part. Only CatalogTab has text in a tab. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both can show content, and have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus and control another part. Only Tab · spark has a tab that can be disabled, and has room for content in a tab. |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both can show content, and have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus, show content and control another part. Only SparkTab has a tab that can be disabled, and has room for content in a tab. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
