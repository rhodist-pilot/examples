---
name: CartBadge
repository: rhodist-pilot/acme-storefront
source: src/components/CartBadge.vue
framework: Vue
written or installed: written
owner: none
score: 65.12
findings:
  - accessibility tests
  - border tokens
  - changelog
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - rtl layout awareness
  - spacing tokens
  - state coverage
  - text overflow handling
  - theme compatibility
  - typography tokens
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CartBadge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CartBadge
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["CartBadge"]{1.0000, 0.0950, 1.0000, 0.2857, 0.4000, 1.0000, 1.0000, 1.0000, 0.4444, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 6 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Internationalization

- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CartBadge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CartBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge: [0.60, 0.73]
    WaNumberTicker: [0.58, 0.68]
    WaCounter: [0.56, 0.72]
    PriceTag: [0.56, 0.62]
    ScrollNumber: [0.56, 0.67]
    SortButton: [0.50, 0.42]
    CssVarsTable: [0.48, 0.41]
    DataAttrsTable: [0.48, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both are text. Both can appear only sometimes, have text that can carry a label and show content, and have room for content in text. | Only this one has text that can be hidden. |
| [WaNumberTicker](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberticker.md) | @awesome.me/webawesome | Lit | 75.8 | Both are text. Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has text that can carry a label, and has room for content in text. |
| [WaCounter](../rhodist-pilot-webawesome/awesome-me-webawesome-wacounter.md) | @awesome.me/webawesome | Lit | 78.2 | Both are text. Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has text that can carry a label, and has room for content in text. Only WaCounter has room for content. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can be hidden, and has room for content in text. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can be hidden, and has room for content in text. |
| [SortButton](../rhodist-pilot-naive-ui/naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both are text. Both can appear only sometimes, and have text that can carry a label, be hidden and show content. | Only this one has room for content in text. Only SortButton has text that can be disabled and be pressed, and has an icon in text. |
| [CssVarsTable](../rhodist-pilot-bits-ui/docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Only this one has text that can carry a label. Not found in CssVarsTable: what it is for. |
| [DataAttrsTable](../rhodist-pilot-bits-ui/docs-dataattrstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Only this one has text that can carry a label. Not found in DataAttrsTable: what it is for. |
