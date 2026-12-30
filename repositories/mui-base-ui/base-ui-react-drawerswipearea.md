---
name: DrawerSwipeArea
repository: mui/base-ui
source: drawer/swipe-area/DrawerSwipeArea.mjs
framework: React
written or installed: installed
author: MUI Team
score: 88.21
findings:
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DrawerSwipeArea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DrawerSwipeArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DrawerSwipeArea"]{1.0000, 1.0000, 0.8400, 1.0000, 0.8572, 0.6397, 1.0000, 0.2000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 62 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 397 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 4 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `DrawerSwipeArea.mjs:73`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerSwipeArea.mjs:74`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerSwipeArea.mjs:75`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerSwipeArea.mjs:375`: The ref's value `.current` is accessed directly in the effect cleanup function.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 64.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 8.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title DrawerSwipeArea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DrawerSwipeArea: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectScrollDownButton · bits-ui: [0.26, 0.19]
    SelectScrollUpButton · bits-ui: [0.26, 0.19]
    ContextMenuTrigger: [0.24, 0.30]
    NzTabNavOperation: [0.23, 0.28]
    SelectScrollDownButton · radix-ui/react-select: [0.22, 0.18]
    SelectScrollUpButton · radix-ui/react-select: [0.22, 0.18]
    App: [0.22, 0.03]
    Checkbox: [0.22, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectScrollDownButton · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectscrolldownbutton.md) | bits-ui | Svelte | 69.8 | Both can react to hover, be hidden, be pressed and show content. | Only SelectScrollDownButton · bits-ui can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in SelectScrollDownButton · bits-ui: what it is for. |
| [SelectScrollUpButton · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectscrollupbutton.md) | bits-ui | Svelte | 69.8 | Both can react to hover, be hidden, be pressed and show content. | Only SelectScrollUpButton · bits-ui can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in SelectScrollUpButton · bits-ui: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can react to hover, be pressed and show content. | Only this one can be hidden. Only ContextMenuTrigger can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in ContextMenuTrigger: what it is for. |
| [NzTabNavOperation](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both can react to hover, be hidden, be pressed and show content. | Only NzTabNavOperation can appear only sometimes, and has a button that can take focus. Not found in this one: what it is for and what it is made of. |
| [SelectScrollDownButton · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectscrolldownbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, be hidden, be pressed and show content. | Only SelectScrollDownButton · @radix-ui/react-select can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for and what it is made of. |
| [SelectScrollUpButton · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectscrollupbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, be hidden, be pressed and show content. | Only SelectScrollUpButton · @radix-ui/react-select can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for and what it is made of. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover, be pressed and show content. | Only this one can be hidden. Only App can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in App: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can react to hover, be pressed and show content. | Only this one can be hidden. Only Checkbox can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in Checkbox: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
