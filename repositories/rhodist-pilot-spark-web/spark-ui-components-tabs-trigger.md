---
name: Tabs.Trigger
repository: rhodist-pilot/spark-web
source: packages/components/src/tabs/TabsTrigger.tsx
framework: React
written or installed: written
owner: none
score: 83.83
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - translatable text
  - tree shakability
  - visual regression baseline
very similar components:
  - TabsTab
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Tabs.Trigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tabs.Trigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Tabs.Trigger"]{1.0000, 1.0000, 0.8125, 0.6875, 0.8308, 0.1667, 0.9167, 0.8819, 0.6667, 0.5714, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 45203 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, children, className, onKeyDown. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseTabs.Tab"] --> c["Tabs.Trigger"]
  p1["Popover"] --> c
  c --> u0["A11yTabs"]
```

**Components built on Tabs.Trigger**

- [A11yTabs](spark-a11ytabs.md)

## Similarity

```mermaid
quadrantChart
    title Tabs.Trigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tabs.Trigger: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsTab: [0.87, 0.47]
    Tab · acme/react: [0.63, 0.14]
    TabsTrigger · bits-ui: [0.62, 0.30]
    Tab · headlessui/vue: [0.58, 0.52]
    TabsTrigger · radix-ui/react-tabs: [0.50, 0.41]
    CatalogTab: [0.46, 0.13]
    Tab · spark: [0.46, 0.59]
    Tab · material3: [0.45, 0.53]
```

The most similar is TabsTab. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) | @base-ui/react | React | 82.2 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one can appear only sometimes. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one can appear only sometimes, and has a tab that can react to focus. Only Tab · @acme/react has a tab that can take focus, and has room for content in a tab. |
| [TabsTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only TabsTrigger · bits-ui has a tab that can respond to keys, take focus and be disabled. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one can appear only sometimes, and has a tab that can react to focus. Only Tab · @headlessui/vue has a tab that can respond to keys, take focus and be disabled. |
| [TabsTrigger · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabstrigger.md) | @radix-ui/react-tabs | React | 78.2 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab. Only TabsTrigger · @radix-ui/react-tabs has a tab that can respond to keys and be disabled, and has text that can react to focus. |
| [CatalogTab](../rhodist-pilot-spark-android/spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus, show content and control another part. Only CatalogTab has text in a tab. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both can show content, and have a tab that can be pressed and be selected. | Only this one can appear only sometimes, and has a tab that can react to focus and control another part. Only Tab · spark has a tab that can be disabled, and has room for content in a tab. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both can appear only sometimes, and have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus, show content and control another part. Only Tab · material3 has a tab that can be disabled, and has room for content in a tab. |
