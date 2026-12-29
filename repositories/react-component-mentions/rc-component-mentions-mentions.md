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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id, autoFocus, className, defaultValue, notFoundContent, split, style, transitionName, placement, direction, prefix, prefixCls, value, silent, filterOption, validateSearch, onChange, onSelect, onSearch, onFocus, onBlur, getPopupContainer, popupClassName, children, options, classNames, styles, onPopupScroll, Option, suffix, allowClear, disabled, onClear. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: Option. Show a fallback when one is missing, or declare its type. _Effort: medium._
- **Optional inputs left out.** The component uses 24 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 282.2 KB of code from outside its repository, mostly from @rc-component/trigger, @rc-component/menu, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 57 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 409 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Mentions.js:1`: '\_extends' is a function.
  - `Mentions.js:28`: Variable 'allowClear' is declared but never used. Unused variables should start with a '\_'.
  - `Mentions.js:52`: Variable 'visible' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input count.** The component takes 34 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: notFoundContent (slot), popupRender (slot). Rename them to match. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
