---
name: Loading
repository: rhodist-pilot/naive-ui
source: src/_internal/loading/src/Loading.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 74.42
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Loading

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Loading
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Loading"]{1.0000, 1.0000, 1.0000, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, show. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 20.4 KB of code from outside its repository, most of it from css-render, @css-render/plugin-bem, @emotion/hash. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NIconSwitchTransition"] --> c["Loading"]
  c --> u0["CascaderOption"]
  c --> u1["DataTable"]
  c --> u2["ExpandTrigger"]
  c --> u3["LogLoader"]
  c --> u4["NButton"]
  c --> u5["SelectMenu"]
  c --> u6["Spin"]
  c --> u7["Suffix"]
  c --> u8["Switch"]
  c --> u9["TreeNodeSwitcher"]
  c --> u10["1 more"]
```

**Components built on Loading**

- [CascaderOption](naive-ui-cascaderoption.md)
- [DataTable](naive-ui-datatable.md)
- [ExpandTrigger](naive-ui-expandtrigger.md)
- [LogLoader](naive-ui-logloader.md)
- [NButton](naive-ui-nbutton.md)
- [SelectMenu](naive-ui-selectmenu.md)
- [Spin](naive-ui-spin.md)
- [Suffix](naive-ui-suffix.md)
- [Switch](naive-ui-switch.md)
- [TreeNodeSwitcher](naive-ui-treenodeswitcher.md)

<details>
<summary>1 more</summary>

- [XButton](naive-ui-xbutton.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Loading
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Loading: [0.93, 0.50] radius: 8, color: #1a7f37
    Spin: [0.61, 0.41]
    Sparkline: [0.55, 0.56]
    WaQrCode: [0.52, 0.48]
    LogLoader: [0.47, 0.28]
    RatingStar: [0.42, 0.68]
    AccountBookFilled: [0.40, 0.44]
    AccountBookOutlined: [0.40, 0.44]
    AccountBookTwoTone: [0.40, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Spin](naive-ui-spin.md) | naive-ui | Vue | 68.8 | Both can appear only sometimes, have an image that can carry a label, have an icon that can draw a picture, and have an icon in an image. | Only Spin has room for content. Not found in Spin: what it is for. |
| [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) | @vendor/chart-kit | React | 77.9 | Both are images. Both can show content, and have an image that can carry a label. | Only this one can appear only sometimes, has an icon that can draw a picture, and has an icon in an image. |
| [WaQrCode](../rhodist-pilot-webawesome/awesome-me-webawesome-waqrcode.md) | @awesome.me/webawesome | Lit | 73.2 | Both are images. Both have an image that can carry a label. | Only this one can appear only sometimes, has an icon that can draw a picture, and has an icon in an image. Only WaQrCode has text in an image. |
| [LogLoader](naive-ui-logloader.md) | naive-ui | Vue | 61.3 | Both can appear only sometimes, have an image that can carry a label, have an icon that can draw a picture, and have an icon in an image. | Only LogLoader has text that can show content. Not found in LogLoader: what it is for. |
| [RatingStar](../rhodist-pilot-spark-android/spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both are images. Both can appear only sometimes, and have an image that can carry a label. | Only this one has an icon that can draw a picture, and has an icon in an image and room for content in an image. Only RatingStar has an image that can show an image or media. |
| [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes and show content, and have an image that can carry a label. | Only this one has an icon that can draw a picture, and has an icon in an image and room for content in an image. Only AccountBookFilled has an image that can take focus and be pressed. |
| [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes and show content, and have an image that can carry a label. | Only this one has an icon that can draw a picture, and has an icon in an image and room for content in an image. Only AccountBookOutlined has an image that can take focus and be pressed. |
| [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes and show content, and have an image that can carry a label. | Only this one has an icon that can draw a picture, and has an icon in an image and room for content in an image. Only AccountBookTwoTone has an image that can take focus and be pressed. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
