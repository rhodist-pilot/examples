---
name: Attachments
repository: ant-design/x
source: es/attachments/index.js
framework: React
written or installed: installed
owner: none
score: 72.35
findings:
  - component description
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Attachments

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Attachments
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Attachments"]{1.0000, 0.7778, 0.0000, 0.5000, 0.9375, 1.0000, 0.8000, 0.3333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rootClassName, style, className, classNames, styles, children, disabled, placeholder, getDropContainer, items, overflow, onChange, onRemove, maxCount. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 10 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 275.2 KB of code from outside its repository, most of it from @ant-design/cssinjs, @ant-design/icons, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 75394 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12883 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AttachmentContext.Provider"] --> c["Attachments"]
  p1["DropArea"] --> c
  p2["FileList"] --> c
  p3["PlaceholderUploader"] --> c
  p4["SilentUploader"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Attachments
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Attachments: [0.93, 0.50] radius: 8, color: #1a7f37
    Placeholder: [0.67, 0.57]
    SilentUploader: [0.42, 0.50]
    Upload: [0.42, 0.67]
    Upload.Dragger: [0.42, 0.57]
    Typography.Link: [0.40, 0.59]
    Base: [0.36, 0.42]
    Prompts: [0.36, 0.54]
    Typography.Paragraph: [0.36, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Placeholder](ant-design-x-placeholder.md) | @ant-design/x | React | 76.6 | Both can take drag and drop, have an article that can show content, have a link that can carry a label, and have text that can react to hover. | Not found in either: what it is for. |
| [SilentUploader](ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only this one has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in this one: what it is for. |
| [Upload](../rhodist-pilot-ant-design/antd-upload.md) | antd | React | 82.5 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only this one has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in this one: what it is for. |
| [Upload.Dragger](../rhodist-pilot-ant-design/antd-upload-dragger.md) | antd | React | 76.8 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only this one has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in this one: what it is for. |
| [Typography.Link](../rhodist-pilot-ant-design/antd-typography-link.md) | antd | React | 78.0 | Both have an article that can show content, have text that can react to hover, have a text field that can show content, and have a link that can show content. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in this one: what it is for. |
| [Base](../rhodist-pilot-ant-design/antd-base.md) | antd | React | 67.3 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in this one: what it is for. |
| [Prompts](ant-design-x-prompts.md) | @ant-design/x | React | 74.8 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in either: what it is for. |
| [Typography.Paragraph](../rhodist-pilot-ant-design/antd-typography-paragraph.md) | antd | React | 75.5 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
