---
name: DrawerPopup
repository: mui/base-ui
source: drawer/popup/DrawerPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 73.76
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - semantic elements
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DrawerPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DrawerPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DrawerPopup"]{0.5000, 1.0000, 0.8000, 0.5714, 0.8572, 0.6600, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 46. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 324 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `DrawerPopup.mjs:118`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerPopup.mjs:119`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerPopup.mjs:120`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 87162 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11068 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FloatingFocusManager"] --> c["DrawerPopup"]
```

## Similarity

```mermaid
quadrantChart
    title DrawerPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DrawerPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverPopup: [0.28, 0.60]
    RadioGroup: [0.28, 0.64]
    WaCheckboxGroup: [0.26, 0.58]
    AlertDialog.Content: [0.26, 0.56]
    Dialog.Content: [0.26, 0.63]
    DialogPopup: [0.26, 0.54]
    Drawer.Content: [0.26, 0.62]
    CheckboxGroup: [0.19, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverPopup](base-ui-react-popoverpopup.md) | @base-ui/react | React | 79.6 | Both can carry a description, respond to keys, carry a label and show content. | Only this one can be hidden. Not found in this one: what it is for. |
| [RadioGroup](../rhodist-pilot-headlessui/headlessui-vue-radiogroup.md) | @headlessui/vue | Vue | 82.3 | Both can carry a description, respond to keys, carry a label and show content. | Only this one can be hidden. Not found in this one: what it is for. |
| [WaCheckboxGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-wacheckboxgroup.md) | @awesome.me/webawesome | Lit | 78.5 | Both can carry a description, be hidden, carry a label and show content. | Only this one can respond to keys. Only WaCheckboxGroup has text in a group and room for content in a group. Not found in this one: what it is for. |
| [AlertDialog.Content](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-content.md) | @spark-ui/components | React | 77.4 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in this one: what it is for. |
| [Dialog.Content](../rhodist-pilot-spark-web/spark-ui-components-dialog-content.md) | @spark-ui/components | React | 81.6 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in this one: what it is for. |
| [DialogPopup](base-ui-react-dialogpopup.md) | @base-ui/react | React | 76.4 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in either: what it is for. |
| [Drawer.Content](../rhodist-pilot-spark-web/spark-ui-components-drawer-content.md) | @spark-ui/components | React | 81.0 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in this one: what it is for. |
| [CheckboxGroup](../rhodist-pilot-spark-web/spark-ui-components-checkboxgroup.md) | @spark-ui/components | React | 83.2 | Both can carry a description, carry a label and show content. | Only this one can respond to keys and be hidden. Only CheckboxGroup has room for content in a group. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
