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
rhodist version: source-28849daf2d67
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

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, style. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 212.1 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: title (slot). _Effort: large._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
