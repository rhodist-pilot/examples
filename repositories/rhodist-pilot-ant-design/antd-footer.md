---
name: Footer
repository: rhodist-pilot/ant-design
source: components/modal/shared.tsx
framework: React
written or installed: written
owner: none
score: 73.38
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - null tolerance
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Footer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Footer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Footer"]{1.0000, 0.8000, 0.2143, 0.8769, 0.5000, 0.9167, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onOk, onCancel. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 132379 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 454.1 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20320 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["DisabledContextProvider"] --> c["Footer"]
  p1["ModalContextProvider"] --> c
  p2["NormalCancelBtn"] --> c
  p3["NormalOkBtn"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Footer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Footer: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.73, 0.69]
    ActionButton · ant-design/x: [0.71, 0.56]
    ActionButton · antd: [0.71, 0.60]
    ClearButton: [0.71, 0.55]
    ConfirmCancelBtn: [0.71, 0.34]
    ConfirmOkBtn: [0.71, 0.34]
    LoadingButton: [0.71, 0.36]
    NormalCancelBtn: [0.71, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](antd-button.md) | antd | React | 84.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) | @ant-design/x | React | 64.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [NormalCancelBtn](antd-normalcancelbtn.md) | antd | React | 70.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
