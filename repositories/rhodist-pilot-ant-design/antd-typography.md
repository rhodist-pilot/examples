---
name: Typography
repository: rhodist-pilot/ant-design
source: components/typography/Typography.tsx
framework: React
written or installed: written
owner: none
score: 81.37
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - visual regression baseline
very similar components:
  - InternalTypography
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Typography

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Typography
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Typography"]{1.0000, 0.8167, 0.6080, 0.7400, 0.5000, 1.0000, 1.0000, 0.1818, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 50748 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 173.6 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8708 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: component, id, prefixCls, className, rootClassName, style, classNames, styles, children, aria-label, direction. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["InternalTypography"] --> c["Typography"]
```

## Similarity

```mermaid
quadrantChart
    title Typography
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Typography: [0.93, 0.50] radius: 8, color: #1a7f37
    InternalTypography: [0.79, 0.47]
    ProductCard: [0.18, 0.24]
    Base: [0.09, 0.26]
    Prompts: [0.09, 0.39]
    Typography.Paragraph: [0.09, 0.40]
    Typography.Text: [0.09, 0.40]
    Typography.Title: [0.09, 0.41]
    Welcome: [0.08, 0.40]
```

The most similar is InternalTypography. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InternalTypography](antd-internaltypography.md) | antd | React | 79.3 | Both are articles. Both have an article that can show content, and have room for content in an article. | — |
| [ProductCard](../rhodist-pilot-acme-storefront/acme-storefront-productcard.md) | @acme/storefront | Vue | 65.6 | Both are articles. Both can show content, and have an article. | Only this one has room for content in an article. Only ProductCard has a heading that can show content, has an image that can show an image or media, and has a button that can be disabled. |
| [Base](antd-base.md) | antd | React | 67.3 | Both have an article that can show content. | This one is an article and Base is a text field. Only this one has room for content in an article. Only Base has text that can react to hover, and has a text field that can show content and be disabled. |
| [Prompts](../ant-design-x/ant-design-x-prompts.md) | @ant-design/x | React | 74.8 | Both have an article that can show content. | Only this one has room for content in an article. Only Prompts has text that can react to hover, and has a text field that can show content and be disabled. Not found in Prompts: what it is for. |
| [Typography.Paragraph](antd-typography-paragraph.md) | antd | React | 75.5 | Both have an article that can show content. | This one is an article and Typography.Paragraph is a text field. Only this one has room for content in an article. Only Typography.Paragraph has text that can react to hover, and has a text field that can show content and be disabled. |
| [Typography.Text](antd-typography-text.md) | antd | React | 75.5 | Both have an article that can show content. | This one is an article and Typography.Text is a text field. Only this one has room for content in an article. Only Typography.Text has text that can react to hover, and has a text field that can show content and be disabled. |
| [Typography.Title](antd-typography-title.md) | antd | React | 75.8 | Both have an article that can show content. | This one is an article and Typography.Title is a text field. Only this one has room for content in an article. Only Typography.Title has text that can react to hover, and has a text field that can show content and be disabled. |
| [Welcome](../ant-design-x/ant-design-x-welcome.md) | @ant-design/x | React | 75.6 | Both have an article that can show content. | Only this one has room for content in an article. Only Welcome has text that can react to hover, and has a text field that can show content and be disabled. Not found in Welcome: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
