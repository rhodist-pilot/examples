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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 14 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 76.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 423.5 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, rootClassName, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
