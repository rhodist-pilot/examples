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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, rootClassName, style, children, component, direction, classNames, styles, prefixCls. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 50748 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 173.6 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8708 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
