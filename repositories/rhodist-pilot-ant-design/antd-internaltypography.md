---
name: InternalTypography
repository: rhodist-pilot/ant-design
source: components/typography/Typography.tsx
framework: React
written or installed: written
owner: none
score: 79.28
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Typography
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# InternalTypography

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InternalTypography
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["InternalTypography"]{1.0000, 0.8572, 0.2143, 0.7400, 0.5000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, rootClassName, style, children, component, direction, classNames, styles, prefixCls. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 50.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 173.6 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 8.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["InternalTypography"] --> u0["Base"]
  c --> u1["Typography"]
```

**Components built on InternalTypography**

- [Base](antd-base.md)
- [Typography](antd-typography.md)

## Similarity

```mermaid
quadrantChart
    title InternalTypography
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InternalTypography: [0.93, 0.50] radius: 8, color: #1a7f37
    Typography: [0.79, 0.53]
    ProductCard: [0.18, 0.27]
    Base: [0.09, 0.30]
    Prompts: [0.09, 0.42]
    Typography.Paragraph: [0.09, 0.44]
    Typography.Text: [0.09, 0.44]
    Typography.Title: [0.09, 0.44]
    Welcome: [0.08, 0.44]
```

The most similar is Typography. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Typography](antd-typography.md) | antd | React | 81.4 | Both are articles. Both have an article that can show content, and have room for content in an article. | — |
| [ProductCard](../rhodist-pilot-acme-storefront/acme-storefront-productcard.md) | @acme/storefront | Vue | 65.6 | Both are articles. Both can show content, and have an article. | Only this one has room for content in an article. Only ProductCard has a heading that can show content, has an image that can show an image or media, and has a button that can be disabled. |
| [Base](antd-base.md) | antd | React | 67.3 | Both have an article that can show content. | This one is an article and Base is a text field. Only this one has room for content in an article. Only Base has text that can react to hover, and has a text field that can show content and be disabled. |
| [Prompts](../ant-design-x/ant-design-x-prompts.md) | @ant-design/x | React | 74.8 | Both have an article that can show content. | Only this one has room for content in an article. Only Prompts has text that can react to hover, and has a text field that can show content and be disabled. Not found in Prompts: what it is for. |
| [Typography.Paragraph](antd-typography-paragraph.md) | antd | React | 75.5 | Both have an article that can show content. | This one is an article and Typography.Paragraph is a text field. Only this one has room for content in an article. Only Typography.Paragraph has text that can react to hover, and has a text field that can show content and be disabled. |
| [Typography.Text](antd-typography-text.md) | antd | React | 75.5 | Both have an article that can show content. | This one is an article and Typography.Text is a text field. Only this one has room for content in an article. Only Typography.Text has text that can react to hover, and has a text field that can show content and be disabled. |
| [Typography.Title](antd-typography-title.md) | antd | React | 75.8 | Both have an article that can show content. | This one is an article and Typography.Title is a text field. Only this one has room for content in an article. Only Typography.Title has text that can react to hover, and has a text field that can show content and be disabled. |
| [Welcome](../ant-design-x/ant-design-x-welcome.md) | @ant-design/x | React | 75.6 | Both have an article that can show content. | Only this one has room for content in an article. Only Welcome has text that can react to hover, and has a text field that can show content and be disabled. Not found in Welcome: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
