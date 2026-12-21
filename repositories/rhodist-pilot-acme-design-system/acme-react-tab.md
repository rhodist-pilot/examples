---
name: Tab
repository: rhodist-pilot/acme-design-system
source: src/Tabs/Tabs.tsx
framework: React
written or installed: written
owner: none
score: 61.98
findings:
  - border tokens
  - color tokens
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few hardcoded values
  - input documentation
  - labels from page
  - ssr compatibility
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - usage examples
  - usage guidance
very similar components: none
component version: 2.4.0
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Tab"]{0.8571, 0.7021, 0.6667, 0.0714, 0.0000, 1.0000, 1.0000, 1.0000, 0.7778, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Token resolution safety.** 10 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Performance

- **Dependency weight.** The component delivers 0.4 KB of code from outside its repository, most of it from clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Tab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tab · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Tab · headlessui/vue: [0.67, 0.88]
    TabsTrigger: [0.64, 0.66]
    TabsTab: [0.63, 0.84]
    Tabs.Trigger: [0.63, 0.86]
    Tab · spark: [0.52, 0.95]
    WaTab: [0.51, 0.73]
    SparkTab: [0.50, 0.92]
    Tab · material3: [0.50, 0.89]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can take focus, show content, control another part and be pressed. | Only this one has room for content in a tab. Only Tab · @headlessui/vue has a tab that can respond to keys and be disabled. |
| [TabsTrigger](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can take focus, show content, control another part and be pressed. | Only TabsTrigger has a tab that can react to focus, respond to keys and be disabled. |
| [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) | @base-ui/react | React | 82.2 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can take focus, and has room for content in a tab. Only TabsTab has a tab that can react to focus. |
| [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md) | @spark-ui/components | React | 83.8 | Both are tabs. Both have a tab that can show content, control another part, be pressed and be selected. | Only this one has a tab that can take focus, and has room for content in a tab. Only Tabs.Trigger can appear only sometimes, and has a tab that can react to focus. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be pressed and be selected, and have room for content in a tab. | Only this one has a tab that can take focus and control another part. Only Tab · spark has a tab that can be disabled. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both are tabs. Both have a tab that can take focus and be selected, and have room for content in a tab. | Only this one has a tab that can show content, control another part and be pressed. Only WaTab has a tab that can be disabled. |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be pressed and be selected, and have room for content in a tab. | Only this one has a tab that can take focus, show content and control another part. Only SparkTab has a tab that can be disabled. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both have a tab that can be pressed and be selected, and have room for content in a tab. | Only this one has a tab that can take focus, show content and control another part. Only Tab · material3 can appear only sometimes, and has a tab that can be disabled. |
