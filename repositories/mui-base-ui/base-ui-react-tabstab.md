---
name: TabsTab
repository: mui/base-ui
source: tabs/tab/TabsTab.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.71
findings:
  - component description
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
rhodist version: source-253f0ffe9790
---

# TabsTab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsTab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TabsTab"]{1.0000, 1.0000, 0.7619, 0.4898, 0.8572, 0.7917, 1.0000, 0.3333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `TabsTab.mjs:28`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `TabsTab.mjs:30`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `TabsTab.mjs:34`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 31.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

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
    Tabs.Trigger: [0.87, 0.52]
    Tab · acme/react: [0.63, 0.14]
    TabsTrigger · bits-ui: [0.61, 0.30]
    Tab · headlessui/vue: [0.58, 0.52]
    TabsTrigger · radix-ui/react-tabs: [0.49, 0.43]
    CatalogTab: [0.47, 0.13]
    Tab · spark: [0.46, 0.59]
    SparkTab: [0.45, 0.55]
```

The most similar is Tabs.Trigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md) | @spark-ui/components | React | 85.2 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only Tabs.Trigger can appear only sometimes. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can react to focus. Only Tab · @acme/react has a tab that can take focus, and has room for content in a tab. |
| [TabsTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only TabsTrigger · bits-ui has a tab that can respond to keys, take focus and be disabled. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can react to focus. Only Tab · @headlessui/vue has a tab that can respond to keys, take focus and be disabled. |
| [TabsTrigger · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabstrigger.md) | @radix-ui/react-tabs | React | 79.5 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab. Only TabsTrigger · @radix-ui/react-tabs has a tab that can respond to keys and be disabled, and has text that can react to focus. |
| [CatalogTab](../rhodist-pilot-spark-android/spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus, show content and control another part. Only CatalogTab has text in a tab. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both can show content, and have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus and control another part. Only Tab · spark has a tab that can be disabled, and has room for content in a tab. |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both can show content, and have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus, show content and control another part. Only SparkTab has a tab that can be disabled, and has room for content in a tab. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
