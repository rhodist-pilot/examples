---
name: Mermaid
repository: ant-design/x
source: es/mermaid/Mermaid.js
framework: React
written or installed: installed
owner: none
score: 73.3
findings:
  - component description
  - element access
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - no direct markup
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Mermaid

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Mermaid
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Mermaid"]{1.0000, 1.0000, 0.6570, 0.0000, 0.5000, 0.7353, 1.0000, 1.0000, 0.5500, 0.6250, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, header, prefixCls, style, className, highlightProps, config, actions, classNames, styles, onRenderTypeChange. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 10.7 MB of code from outside its repository, most of it from mermaid, highlight.js, @mermaid-js/parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 66704 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10738 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: header (slot). _Effort: large._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 44. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 353 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `Mermaid.js:81`: Empty fallbacks in spreads are unnecessary
  - `Mermaid.js:223`: Expected expression to be used
  - `Mermaid.js:224`: Expected expression to be used

#### Security

- **Markup written around the framework.** Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Actions"] --> c["Mermaid"]
  p1["CodeHighlighter"] --> c
  p2["Segmented"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Mermaid
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Mermaid: [0.93, 0.50] radius: 8, color: #1a7f37
    Popup: [0.32, 0.33]
    App: [0.31, 0.19]
    RatingGroupItem: [0.30, 0.45]
    ContextMenuTrigger: [0.30, 0.55]
    Group: [0.29, 0.53]
    Transfer.List: [0.29, 0.53]
    Checkbox: [0.27, 0.61]
    Cell: [0.26, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Popup](../react-component-trigger/rc-component-trigger-popup.md) | @rc-component/trigger | React | 63.1 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only App has text that can show content. Not found in either: what it is for. |
| [RatingGroupItem](../rhodist-pilot-bits-ui/bits-ui-ratinggroupitem.md) | bits-ui | Svelte | 70.2 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can react to hover, be pressed, appear only sometimes and show content. | Only this one has room for content. Only ContextMenuTrigger has text that can show content. Not found in either: what it is for. |
| [Group](../rhodist-pilot-ant-design/antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only Group has text that can show content, and has room for content in text. Not found in either: what it is for. |
| [Transfer.List](../rhodist-pilot-ant-design/antd-transfer-list.md) | antd | React | 74.9 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only Transfer.List has text that can show content, and has room for content in text. Not found in either: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can react to hover, be pressed, appear only sometimes and show content. | Only this one has room for content. Only Checkbox has text that can show content, and has room for content in text. Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only Cell can appear elsewhere on the page, and has text that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
