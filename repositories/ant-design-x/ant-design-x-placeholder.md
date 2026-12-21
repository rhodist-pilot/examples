---
name: Placeholder
repository: ant-design/x
source: es/attachments/PlaceholderUploader.js
framework: React
written or installed: installed
owner: none
score: 76.63
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Placeholder

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Placeholder
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Placeholder"]{1.0000, 1.0000, 0.8500, 0.0000, 0.5000, 0.9167, 1.0000, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, placeholder, upload, className, style. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.7 KB of code from outside its repository, most of it from clsx, @babel/runtime. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Flex"] --> c["Placeholder"]
  p1["Typography.Text"] --> c
  p2["Typography.Title"] --> c
  p3["Upload.Dragger"] --> c
  c --> u0["Attachments"]
```

**Components built on Placeholder**

- [Attachments](ant-design-x-attachments.md)

## Similarity

```mermaid
quadrantChart
    title Placeholder
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Placeholder: [0.93, 0.50] radius: 8, color: #1a7f37
    Attachments: [0.67, 0.43]
    SilentUploader: [0.44, 0.43]
    Upload: [0.44, 0.60]
    Upload.Dragger: [0.44, 0.50]
    Typography.Link: [0.42, 0.52]
    Base: [0.38, 0.34]
    Prompts: [0.38, 0.47]
    Typography.Paragraph: [0.38, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Attachments](ant-design-x-attachments.md) | @ant-design/x | React | 72.3 | Both can take drag and drop, have an article that can show content, have a link that can carry a label, and have text that can react to hover. | Not found in either: what it is for. |
| [SilentUploader](ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only this one has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in this one: what it is for. |
| [Upload](../rhodist-pilot-ant-design/antd-upload.md) | antd | React | 82.5 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only this one has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in this one: what it is for. |
| [Upload.Dragger](../rhodist-pilot-ant-design/antd-upload-dragger.md) | antd | React | 76.8 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only this one has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in this one: what it is for. |
| [Typography.Link](../rhodist-pilot-ant-design/antd-typography-link.md) | antd | React | 78.0 | Both have an article that can show content, have text that can react to hover, have a text field that can show content, and have a link that can show content. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in this one: what it is for. |
| [Base](../rhodist-pilot-ant-design/antd-base.md) | antd | React | 67.3 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in this one: what it is for. |
| [Prompts](ant-design-x-prompts.md) | @ant-design/x | React | 74.8 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in either: what it is for. |
| [Typography.Paragraph](../rhodist-pilot-ant-design/antd-typography-paragraph.md) | antd | React | 75.5 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
