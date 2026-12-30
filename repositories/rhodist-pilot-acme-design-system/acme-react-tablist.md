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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: label, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Token fallbacks.** The styles have 10 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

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
    TabsList · radix-ui/react-tabs: [0.31, 0.79]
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
| [TabsList · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab lists. Both have a tab list that can show content. | Only this one has a tab list that can respond to keys and carry a label, and has room for content in a tab list. Only TabsList · @radix-ui/react-tabs can react to focus and take focus, and has a tab list that can run in a set direction. |
| [WaTabGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-watabgroup.md) | @awesome.me/webawesome | Lit | 75.4 | Both can respond to keys, have a tab list that can show content, and have room for content in a tab list. | Only this one has a tab list that can carry a label. Only WaTabGroup can react to focus, be pressed and appear only sometimes. Not found in WaTabGroup: what it is for. |
| [CarouselDots](../rhodist-pilot-naive-ui/naive-ui-carouseldots.md) | naive-ui | Vue | 65.4 | Both are tab lists. Both can respond to keys, and have a tab list. | Only this one has a tab list that can respond to keys, carry a label and show content. Only CarouselDots has a button that can be selected, react to hover and respond to keys. |
| [MainView](../rhodist-pilot-spark-ios/sparkdemo-mainview.md) | SparkDemo | SwiftUI | 82.1 | Both are tab lists. Both have a tab list. | Only this one has a tab list that can respond to keys, carry a label and show content. Only MainView has a navigation that can open a popup, has a list that can go somewhere, and has a link that can hold a value. |
