---
name: Mentions
repository: react-component/mentions
source: es/Mentions.js
framework: React
written or installed: installed
owner: none
score: 71.43
findings:
  - component description
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - required input defaults
  - simple functions
  - small files
  - ssr compatibility
  - tree shakability
very similar components: none
component version: 1.14.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Mentions

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Mentions
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Mentions"]{1.0000, 1.0000, 0.7304, 0.0168, 0.5238, 0.7197, 1.0000, 0.8000, 0.1091, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, autoFocus, className, defaultValue, notFoundContent, split, style, transitionName, placement, direction, prefix, prefixCls, value, silent, filterOption, validateSearch, onChange, onSelect, onSearch, onFocus, onBlur, getPopupContainer, popupClassName, children, options, classNames, styles, onPopupScroll, Option, suffix, allowClear, disabled, onClear. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required input 'Option', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 24 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 282.2 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/menu, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 57. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 409 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `Mentions.js:1`: '\_extends' is a function.
  - `Mentions.js:28`: Variable 'allowClear' is declared but never used. Unused variables should start with a '\_'.
  - `Mentions.js:52`: Variable 'visible' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input count.** The component takes 34 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: notFoundContent (slot), popupRender (slot). _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseInput"] --> c["Mentions"]
  p1["InternalMentions"] --> c
  p2["KeywordTrigger"] --> c
  p3["MentionsContext.Provider"] --> c
  p4["TextArea"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Mentions
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Mentions: [0.93, 0.50] radius: 8, color: #1a7f37
    Editable: [0.67, 0.54]
    Input.TextArea: [0.67, 0.55]
    TextArea: [0.67, 0.58]
    Base: [0.55, 0.43]
    Prompts: [0.55, 0.56]
    Typography.Paragraph: [0.55, 0.57]
    Typography.Text: [0.55, 0.57]
    Typography.Title: [0.55, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 73.9 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Not found in this one: what it is for. |
| [Input.TextArea](../rhodist-pilot-ant-design/antd-input-textarea.md) | antd | React | 74.6 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Not found in this one: what it is for. |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Not found in this one: what it is for. |
| [Base](../rhodist-pilot-ant-design/antd-base.md) | antd | React | 67.3 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Base has text that can react to hover and be hidden. Not found in this one: what it is for. |
| [Prompts](../ant-design-x/ant-design-x-prompts.md) | @ant-design/x | React | 74.8 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Prompts has text that can react to hover and be hidden. Not found in either: what it is for. |
| [Typography.Paragraph](../rhodist-pilot-ant-design/antd-typography-paragraph.md) | antd | React | 75.5 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Paragraph has text that can react to hover and be hidden. Not found in this one: what it is for. |
| [Typography.Text](../rhodist-pilot-ant-design/antd-typography-text.md) | antd | React | 75.5 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Text has text that can react to hover and be hidden. Not found in this one: what it is for. |
| [Typography.Title](../rhodist-pilot-ant-design/antd-typography-title.md) | antd | React | 75.8 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Title has text that can react to hover and be hidden. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
