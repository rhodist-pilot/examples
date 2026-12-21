---
name: ScrollAreaRoot
repository: mui/base-ui
source: scroll-area/root/ScrollAreaRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 76.32
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
  - translatable text
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ScrollAreaRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollAreaRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ScrollAreaRoot"]{1.0000, 1.0000, 0.8000, 0.5714, 0.8572, 0.6667, 1.0000, 0.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 38. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ScrollAreaRoot.mjs:45`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ScrollAreaRoot.mjs:46`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ScrollAreaRoot.mjs:48`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 22439 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ScrollAreaRootContext.Provider"] --> c["ScrollAreaRoot"]
```

## Similarity

```mermaid
quadrantChart
    title ScrollAreaRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollAreaRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuTrigger: [0.27, 0.48]
    App: [0.24, 0.14]
    Checkbox: [0.24, 0.56]
    Group: [0.24, 0.48]
    Transfer.List: [0.24, 0.48]
    ScrollBar: [0.22, 0.37]
    Mermaid: [0.21, 0.45]
    Popup: [0.21, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 75.1 | Both can react to hover, be pressed and show content. | Only ContextMenuTrigger can appear only sometimes. Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover, be pressed and show content. | Only App can appear only sometimes. Not found in either: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can react to hover, be pressed and show content. | Only Checkbox can appear only sometimes, and has room for content in text. Not found in either: what it is for. |
| [Group](../rhodist-pilot-ant-design/antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can react to hover, be pressed and show content. | Only Group can appear only sometimes, and has room for content in text. Not found in either: what it is for. |
| [Transfer.List](../rhodist-pilot-ant-design/antd-transfer-list.md) | antd | React | 74.9 | Both can react to hover, be pressed and show content. | Only Transfer.List can appear only sometimes, and has room for content in text. Not found in either: what it is for. |
| [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) | @rc-component/virtual-list | React | 68.7 | Both can react to hover and be pressed. | Only this one can show content. Not found in either: what it is for. |
| [Mermaid](../ant-design-x/ant-design-x-mermaid.md) | @ant-design/x | React | 73.3 | Both can react to hover, be pressed and show content. | Only Mermaid can appear only sometimes. Not found in either: what it is for. |
| [Popup](../react-component-trigger/rc-component-trigger-popup.md) | @rc-component/trigger | React | 63.1 | Both can react to hover, be pressed and show content. | Only Popup can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
