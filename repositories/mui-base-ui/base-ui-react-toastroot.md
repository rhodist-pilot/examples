---
name: ToastRoot
repository: mui/base-ui
source: toast/root/ToastRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 76.39
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# ToastRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToastRoot"]{0.6667, 1.0000, 0.8000, 0.5714, 0.8572, 0.6306, 1.0000, 0.1250, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 87. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 430 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ToastRoot.mjs:45`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ToastRoot.mjs:46`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ToastRoot.mjs:48`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 32716 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
    Toast: [0.22, 0.47]
    NzTabNavBar: [0.21, 0.49]
    WaRadioGroup: [0.19, 0.47]
    AlertDialog.Content: [0.18, 0.52]
    Dialog.Content: [0.18, 0.59]
    DialogPopup: [0.18, 0.50]
    Drawer.Content: [0.18, 0.58]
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
| [DialogPopup](base-ui-react-dialogpopup.md) | @base-ui/react | React | 76.4 | Both can carry a description, respond to keys, be hidden and carry a label. | Only this one can react to hover, take focus and be pressed. Not found in either: what it is for. |
| [Drawer.Content](../rhodist-pilot-spark-web/spark-ui-components-drawer-content.md) | @spark-ui/components | React | 81.0 | Both can carry a description, respond to keys, be hidden and carry a label. | Only this one can react to hover, take focus and be pressed. Not found in this one: what it is for. |
| [DrawerPopup](base-ui-react-drawerpopup.md) | @base-ui/react | React | 73.8 | Both can carry a description, respond to keys, be hidden and carry a label. | Only this one can react to hover, take focus and be pressed. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
