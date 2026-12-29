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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 45.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, children, className, onKeyDown. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    TabsTab: [0.87, 0.50]
    Tab · acme/react: [0.63, 0.14]
    TabsTrigger · bits-ui: [0.62, 0.30]
    Tab · headlessui/vue: [0.58, 0.52]
    TabsTrigger · radix-ui/react-tabs: [0.50, 0.43]
    CatalogTab: [0.46, 0.13]
    Tab · spark: [0.46, 0.59]
    Tab · material3: [0.45, 0.53]
```

The most similar is TabsTab. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) | @base-ui/react | React | 83.7 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one can appear only sometimes. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one can appear only sometimes, and has a tab that can react to focus. Only Tab · @acme/react has a tab that can take focus, and has room for content in a tab. |
| [TabsTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only TabsTrigger · bits-ui has a tab that can respond to keys, take focus and be disabled. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one can appear only sometimes, and has a tab that can react to focus. Only Tab · @headlessui/vue has a tab that can respond to keys, take focus and be disabled. |
| [TabsTrigger · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabstrigger.md) | @radix-ui/react-tabs | React | 79.5 | Both are tabs. Both have a tab that can react to focus, show content, control another part and be pressed. | Only this one has a tab. Only TabsTrigger · @radix-ui/react-tabs has a tab that can respond to keys and be disabled, and has text that can react to focus. |
| [CatalogTab](../rhodist-pilot-spark-android/spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus, show content and control another part. Only CatalogTab has text in a tab. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both can show content, and have a tab that can be pressed and be selected. | Only this one can appear only sometimes, and has a tab that can react to focus and control another part. Only Tab · spark has a tab that can be disabled, and has room for content in a tab. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both can appear only sometimes, and have a tab that can be pressed and be selected. | Only this one has a tab that can react to focus, show content and control another part. Only Tab · material3 has a tab that can be disabled, and has room for content in a tab. |
