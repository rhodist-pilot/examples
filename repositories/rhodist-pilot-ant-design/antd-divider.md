---
name: Divider
repository: rhodist-pilot/ant-design
source: components/divider/index.tsx
framework: React
written or installed: written
owner: none
score: 81.05
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Divider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Divider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Divider"]{0.7500, 1.0000, 0.7714, 0.7500, 0.7400, 0.5000, 0.8625, 1.0000, 1.0000, 0.1250, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 14 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 76434 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 423.5 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12657 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, type, orientation, vertical, titlePlacement, orientationMargin, className, rootClassName, children, dashed, variant, style, size, plain, classNames, styles. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 21. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Divider"] --> u0["ColorPickerPanel"]
  c --> u1["Conversations"]
```

**Components built on Divider**

- [ColorPickerPanel](antd-colorpickerpanel.md)
- [Conversations](../ant-design-x/ant-design-x-conversations.md)

## Similarity

```mermaid
quadrantChart
    title Divider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Divider: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorIndicator: [0.47, 0.22]
    DataAttrsValueContentMobile: [0.47, 0.15]
    Divider.Content: [0.47, 0.48]
    PropsTypeContentMobile: [0.47, 0.09]
    RatingDisplay.Count: [0.47, 0.44]
    RatingDisplay.Value: [0.47, 0.48]
    Select.Value: [0.47, 0.51]
    AvatarFallback: [0.47, 0.15]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorIndicator](../rhodist-pilot-naive-ui/naive-ui-colorindicator.md) | naive-ui | Vue | 64.0 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text in a separator and a separator. Only ColorIndicator has text. Not found in ColorIndicator: what it is for. |
| [DataAttrsValueContentMobile](../rhodist-pilot-bits-ui/docs-dataattrsvaluecontentmobile.md) | docs | Svelte | 59.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text in a separator and a separator. Only DataAttrsValueContentMobile has text. Not found in DataAttrsValueContentMobile: what it is for. |
| [Divider.Content](../rhodist-pilot-spark-web/spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both can appear only sometimes, have text that can show content, and have room for content in text. | This one is a separator and Divider.Content is text. Only this one has text in a separator. |
| [PropsTypeContentMobile](../rhodist-pilot-bits-ui/docs-propstypecontentmobile.md) | docs | Svelte | 56.3 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text in a separator and a separator. Only PropsTypeContentMobile has text. Not found in PropsTypeContentMobile: what it is for. |
| [RatingDisplay.Count](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both can appear only sometimes, have text that can show content, and have room for content in text. | This one is a separator and RatingDisplay.Count is text. Only this one has text in a separator. |
| [RatingDisplay.Value](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-value.md) | @spark-ui/components | React | 79.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | This one is a separator and RatingDisplay.Value is text. Only this one has text in a separator. |
| [Select.Value](../rhodist-pilot-spark-web/spark-ui-components-select-value.md) | @spark-ui/components | React | 81.7 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text in a separator and a separator. Only Select.Value has text. Not found in Select.Value: what it is for. |
| [AvatarFallback](../rhodist-pilot-bits-ui/bits-ui-avatarfallback.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text in a separator and a separator. Only AvatarFallback has text and room for content. Not found in AvatarFallback: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
