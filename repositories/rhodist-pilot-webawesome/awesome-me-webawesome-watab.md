---
name: WaTab
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/tab/tab.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.77
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - no known vulnerabilities
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# WaTab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaTab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaTab"]{1.0000, 1.0000, 0.8333, 0.1905, 0.5692, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: active, role. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: panel, role, slot. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaTab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaTab: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.62, 0.69]
    Tab · material3: [0.61, 0.66]
    Tab · spark: [0.60, 0.72]
    Tab · headlessui/vue: [0.52, 0.65]
    Tab · acme/react: [0.51, 0.27]
    TabsTrigger: [0.51, 0.43]
    NavigationRailItem: [0.46, 0.71]
    SparkNavigationRailItem: [0.46, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be disabled and be selected, and have room for content in a tab. | Only this one has a tab that can take focus. Only SparkTab has a tab that can be pressed. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both have a tab that can be disabled and be selected, and have room for content in a tab. | Only this one has a tab that can take focus. Only Tab · material3 can appear only sometimes, and has a tab that can be pressed. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be disabled and be selected, and have room for content in a tab. | Only this one has a tab that can take focus. Only Tab · spark has a tab that can be pressed. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can take focus, be disabled and be selected. | Only this one has room for content in a tab. Only Tab · @headlessui/vue has a tab that can respond to keys, show content and control another part. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can take focus and be selected, and have room for content in a tab. | Only this one has a tab that can be disabled. Only Tab · @acme/react has a tab that can show content, control another part and be pressed. |
| [TabsTrigger](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can take focus, be disabled and be selected, and have room for content in a tab. | Only TabsTrigger has a tab that can react to focus, respond to keys and show content. |
| [NavigationRailItem](../rhodist-pilot-spark-android/spark-navigationrailitem.md) | spark | Jetpack Compose | 88.5 | Both are tabs. Both have a tab that can be disabled and be selected. | Only this one can show content, has a tab that can take focus, and has room for content in a tab. Only NavigationRailItem has a tab that can be pressed, and has an image that can show an image or media and carry a label. |
| [SparkNavigationRailItem](../rhodist-pilot-spark-android/spark-sparknavigationrailitem.md) | spark | Jetpack Compose | 83.6 | Both are tabs. Both have a tab that can be disabled and be selected. | Only this one can show content, has a tab that can take focus, and has room for content in a tab. Only SparkNavigationRailItem has a tab that can be pressed, and has an image that can show an image or media and carry a label. |
