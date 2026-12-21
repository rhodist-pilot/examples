---
name: TabList
repository: rhodist-pilot/acme-design-system
source: src/Tabs/Tabs.tsx
framework: React
written or installed: written
owner: none
score: 62.14
findings:
  - border tokens
  - color tokens
  - component description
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

# TabList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TabList"]{0.7500, 0.7021, 0.8000, 0.0714, 0.0000, 1.0000, 1.0000, 1.0000, 0.7778, 0.2500, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: label, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Token resolution safety.** 10 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TabList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabList · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    TabList · fixture/feature-vue-compound: [0.64, 0.97]
    TabNavList: [0.38, 0.61]
    TabsList · bits-ui: [0.38, 0.54]
    TabList · headlessui/vue: [0.34, 0.86]
    TabsList · radix-ui/react-tabs: [0.31, 0.78]
    WaTabGroup: [0.30, 0.72]
    CarouselDots: [0.25, 0.55]
    MainView: [0.17, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabList · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tablist.md) | @fixture/feature-vue-compound | Vue | 93.8 | Both are tab lists. Both have a tab list that can carry a label and show content, and have room for content in a tab list. | Only this one has a tab list that can respond to keys. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both are tab lists. Both can carry a label and show content, and have a tab list that can respond to keys. | Only this one has a tab list that can carry a label and show content. Only TabNavList has a tab list that can run in a set direction, and has a button that can carry a label and show content. |
| [TabsList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabslist.md) | bits-ui | Svelte | 64.5 | Both are tab lists. Both have a tab list that can show content, and have room for content in a tab list. | Only this one has a tab list that can respond to keys and carry a label. Only TabsList · bits-ui can appear only sometimes, has a tab list that can run in a set direction, and has room for content. |
| [TabList · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tablist.md) | @headlessui/vue | Vue | 83.6 | Both are tab lists. Both have a tab list that can show content. | Only this one has a tab list that can respond to keys and carry a label, and has room for content in a tab list. Only TabList · @headlessui/vue has a tab list that can run in a set direction. |
| [TabsList · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 78.8 | Both are tab lists. Both have a tab list that can show content. | Only this one has a tab list that can respond to keys and carry a label, and has room for content in a tab list. Only TabsList · @radix-ui/react-tabs can react to focus and take focus, and has a tab list that can run in a set direction. |
| [WaTabGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-watabgroup.md) | @awesome.me/webawesome | Lit | 75.4 | Both can respond to keys, have a tab list that can show content, and have room for content in a tab list. | Only this one has a tab list that can carry a label. Only WaTabGroup can react to focus, be pressed and appear only sometimes. Not found in WaTabGroup: what it is for. |
| [CarouselDots](../rhodist-pilot-naive-ui/naive-ui-carouseldots.md) | naive-ui | Vue | 65.4 | Both are tab lists. Both can respond to keys, and have a tab list. | Only this one has a tab list that can respond to keys, carry a label and show content. Only CarouselDots has a button that can be selected, react to hover and respond to keys. |
| [MainView](../rhodist-pilot-spark-ios/sparkdemo-mainview.md) | SparkDemo | SwiftUI | 82.1 | Both are tab lists. Both have a tab list. | Only this one has a tab list that can respond to keys, carry a label and show content. Only MainView has a navigation that can open a popup, has a list that can go somewhere, and has a link that can hold a value. |
