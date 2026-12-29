---
name: Welcome
repository: ant-design/x
source: es/welcome/index.js
framework: React
written or installed: installed
owner: none
score: 75.61
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Welcome

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Welcome
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Welcome"]{1.0000, 0.7214, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.5455, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, rootClassName, className, style, variant, classNames, styles, icon, title, description, extra. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 167.8 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 23.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot), title (slot), description (slot), extra (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.js:50`: React Hook useMemo has missing dependencies: 'classNames.icon', 'styles.icon', 'contextConfig.classNames.icon', and 'prefixCls'
  - `index.js:60`: React Hook useMemo has missing dependencies: 'contextConfig.classNames.title', 'styles.title', 'prefixCls', and 'classNames.title'
  - `index.js:70`: React Hook useMemo has missing dependencies: 'styles.extra', 'contextConfig.classNames.extra', 'prefixCls', and 'classNames.extra'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Flex"] --> c["Welcome"]
  p1["Typography.Text"] --> c
  p2["Typography.Title"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Welcome
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Welcome: [0.93, 0.50] radius: 8, color: #1a7f37
    Base: [0.71, 0.36]
    Prompts: [0.71, 0.49]
    Typography.Paragraph: [0.71, 0.50]
    Typography.Text: [0.71, 0.50]
    Typography.Title: [0.71, 0.50]
    Typography.Link: [0.66, 0.54]
    Mentions: [0.54, 0.43]
    Editable: [0.53, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Base](../rhodist-pilot-ant-design/antd-base.md) | antd | React | 67.3 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in this one: what it is for. |
| [Prompts](ant-design-x-prompts.md) | @ant-design/x | React | 74.8 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in either: what it is for. |
| [Typography.Paragraph](../rhodist-pilot-ant-design/antd-typography-paragraph.md) | antd | React | 75.5 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in this one: what it is for. |
| [Typography.Text](../rhodist-pilot-ant-design/antd-typography-text.md) | antd | React | 75.5 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in this one: what it is for. |
| [Typography.Title](../rhodist-pilot-ant-design/antd-typography-title.md) | antd | React | 75.8 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in this one: what it is for. |
| [Typography.Link](../rhodist-pilot-ant-design/antd-typography-link.md) | antd | React | 78.0 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only Typography.Link has a link that can go somewhere. Not found in this one: what it is for. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden. Not found in either: what it is for. |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 73.9 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
