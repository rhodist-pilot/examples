---
name: DrawerSwipeArea
repository: mui/base-ui
source: drawer/swipe-area/DrawerSwipeArea.mjs
framework: React
written or installed: installed
author: MUI Team
score: 87.25
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DrawerSwipeArea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DrawerSwipeArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DrawerSwipeArea"]{1.0000, 1.0000, 0.8400, 1.0000, 0.8572, 0.6397, 1.0000, 0.2000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 62. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 397 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `DrawerSwipeArea.mjs:73`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerSwipeArea.mjs:74`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerSwipeArea.mjs:75`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerSwipeArea.mjs:375`: The ref's value `.current` is accessed directly in the effect cleanup function.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 64941 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8588 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title DrawerSwipeArea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DrawerSwipeArea: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectScrollDownButton · bits-ui: [0.26, 0.21]
    SelectScrollUpButton · bits-ui: [0.26, 0.21]
    ContextMenuTrigger: [0.24, 0.30]
    NzTabNavOperation: [0.23, 0.29]
    SelectScrollDownButton · radix-ui/react-select: [0.22, 0.20]
    SelectScrollUpButton · radix-ui/react-select: [0.22, 0.20]
    App: [0.22, 0.03]
    Checkbox: [0.22, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectScrollDownButton · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectscrolldownbutton.md) | bits-ui | Svelte | 69.8 | Both can react to hover, be hidden, be pressed and show content. | Only SelectScrollDownButton · bits-ui can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in SelectScrollDownButton · bits-ui: what it is for. |
| [SelectScrollUpButton · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectscrollupbutton.md) | bits-ui | Svelte | 69.8 | Both can react to hover, be hidden, be pressed and show content. | Only SelectScrollUpButton · bits-ui can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in SelectScrollUpButton · bits-ui: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 75.1 | Both can react to hover, be pressed and show content. | Only this one can be hidden. Only ContextMenuTrigger can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in ContextMenuTrigger: what it is for. |
| [NzTabNavOperation](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both can react to hover, be hidden, be pressed and show content. | Only NzTabNavOperation can appear only sometimes, and has a button that can take focus. Not found in this one: what it is for and what it is made of. |
| [SelectScrollDownButton · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectscrolldownbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, be hidden, be pressed and show content. | Only SelectScrollDownButton · @radix-ui/react-select can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for and what it is made of. |
| [SelectScrollUpButton · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectscrollupbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, be hidden, be pressed and show content. | Only SelectScrollUpButton · @radix-ui/react-select can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for and what it is made of. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover, be pressed and show content. | Only this one can be hidden. Only App can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in App: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can react to hover, be pressed and show content. | Only this one can be hidden. Only Checkbox can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in Checkbox: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
