---
name: ToastRoot
repository: mui/base-ui
source: toast/root/ToastRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 77.35
findings:
  - component description
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - loading state handling
  - null tolerance
  - semantic elements
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ToastRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToastRoot"]{0.6667, 1.0000, 0.8000, 0.5714, 0.8572, 0.6306, 1.0000, 0.1250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Code Quality

- **Complexity.** One function has 87 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 430 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ToastRoot.mjs:45`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ToastRoot.mjs:46`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ToastRoot.mjs:48`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 32.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ToastRootContext.Provider"] --> c["ToastRoot"]
  c --> u0["Toast"]
```

**Components built on ToastRoot**

- [Toast](../rhodist-pilot-spark-web/spark-ui-components-toast.md)

## Similarity

```mermaid
quadrantChart
    title ToastRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToastRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    Toast: [0.22, 0.46]
    NzTabNavBar: [0.21, 0.47]
    WaRadioGroup: [0.19, 0.45]
    AlertDialog.Content: [0.18, 0.50]
    Dialog.Content: [0.18, 0.57]
    DialogPopup: [0.18, 0.50]
    Drawer.Content: [0.18, 0.56]
    DrawerPopup: [0.18, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toast](../rhodist-pilot-spark-web/spark-ui-components-toast.md) | @spark-ui/components | React | 74.8 | Both can carry a description, react to hover, respond to keys and be hidden. | Only Toast can appear only sometimes, has a button that can react to focus, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NzTabNavBar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabnavbar.md) | ng-zorro-antd | Angular | 75.8 | Both can react to hover, respond to keys, be hidden and take focus. | Only this one can carry a description and carry a label. Only NzTabNavBar has room for content in a tab list, a tab in a tab list and a list item in a list. Not found in either: what it is for. |
| [WaRadioGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-waradiogroup.md) | @awesome.me/webawesome | Lit | 74.4 | Both can carry a description, respond to keys, be hidden and carry a label. | Only this one can react to hover and take focus. Only WaRadioGroup has a radio group that can run in a set direction, and has text in a radio group and room for content in a radio group. Not found in this one: what it is for. |
| [AlertDialog.Content](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-content.md) | @spark-ui/components | React | 77.4 | Both can carry a description, respond to keys, be hidden and carry a label. | Only this one can react to hover, take focus and be pressed. Not found in this one: what it is for. |
| [Dialog.Content](../rhodist-pilot-spark-web/spark-ui-components-dialog-content.md) | @spark-ui/components | React | 81.6 | Both can carry a description, respond to keys, be hidden and carry a label. | Only this one can react to hover, take focus and be pressed. Not found in this one: what it is for. |
| [DialogPopup](base-ui-react-dialogpopup.md) | @base-ui/react | React | 77.3 | Both can carry a description, respond to keys, be hidden and carry a label. | Only this one can react to hover, take focus and be pressed. Not found in either: what it is for. |
| [Drawer.Content](../rhodist-pilot-spark-web/spark-ui-components-drawer-content.md) | @spark-ui/components | React | 81.0 | Both can carry a description, respond to keys, be hidden and carry a label. | Only this one can react to hover, take focus and be pressed. Not found in this one: what it is for. |
| [DrawerPopup](base-ui-react-drawerpopup.md) | @base-ui/react | React | 74.7 | Both can carry a description, respond to keys, be hidden and carry a label. | Only this one can react to hover, take focus and be pressed. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
