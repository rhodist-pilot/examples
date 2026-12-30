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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, rootClassName, style, className, classNames, styles, children, disabled, placeholder, getDropContainer, items, overflow, onChange, onRemove, maxCount. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 275.2 KB of code from outside its repository, mostly from @ant-design/cssinjs, @ant-design/icons, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 75.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
    Prompts: [0.36, 0.58]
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
| [Prompts](ant-design-x-prompts.md) | @ant-design/x | React | 77.0 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in either: what it is for. |
| [Typography.Paragraph](../rhodist-pilot-ant-design/antd-typography-paragraph.md) | antd | React | 75.5 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one can take drag and drop, has a link that can carry a label, and has text that can react to focus. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
