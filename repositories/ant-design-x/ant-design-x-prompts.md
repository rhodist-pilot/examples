---
name: Prompts
repository: ant-design/x
source: es/prompts/index.js
framework: React
written or installed: installed
owner: none
score: 74.75
findings:
  - component description
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - translatable text
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Prompts

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Prompts
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Prompts"]{1.0000, 0.7688, 0.4835, 0.5000, 0.8667, 1.0000, 0.4000, 0.1538, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 212.1 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["Prompts"]
  p1["Typography.Title"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Prompts
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Prompts: [0.93, 0.50] radius: 8, color: #1a7f37
    Base: [0.72, 0.38]
    Typography.Paragraph: [0.72, 0.51]
    Typography.Text: [0.72, 0.51]
    Typography.Title: [0.72, 0.52]
    Welcome: [0.71, 0.51]
    Typography.Link: [0.67, 0.55]
    Mentions: [0.55, 0.44]
    Editable: [0.54, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Base](../rhodist-pilot-ant-design/antd-base.md) | antd | React | 67.3 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in this one: what it is for. |
| [Typography.Paragraph](../rhodist-pilot-ant-design/antd-typography-paragraph.md) | antd | React | 75.5 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in this one: what it is for. |
| [Typography.Text](../rhodist-pilot-ant-design/antd-typography-text.md) | antd | React | 75.5 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in this one: what it is for. |
| [Typography.Title](../rhodist-pilot-ant-design/antd-typography-title.md) | antd | React | 75.8 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in this one: what it is for. |
| [Welcome](ant-design-x-welcome.md) | @ant-design/x | React | 75.6 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in either: what it is for. |
| [Typography.Link](../rhodist-pilot-ant-design/antd-typography-link.md) | antd | React | 78.0 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only Typography.Link has a link that can go somewhere. Not found in this one: what it is for. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden. Not found in either: what it is for. |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 73.9 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
