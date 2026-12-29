---
name: DrawerPopup
repository: mui/base-ui
source: drawer/popup/DrawerPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 74.72
findings:
  - component description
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
rhodist version: source-104857db1256
---

# DrawerPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DrawerPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DrawerPopup"]{0.5000, 1.0000, 0.8000, 0.5714, 0.8572, 0.6600, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Code Quality

- **Complexity.** One function has 46 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 324 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `DrawerPopup.mjs:118`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerPopup.mjs:119`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `DrawerPopup.mjs:120`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 87.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
    RadioGroup: [0.28, 0.63]
    WaCheckboxGroup: [0.26, 0.56]
    AlertDialog.Content: [0.26, 0.54]
    Dialog.Content: [0.26, 0.62]
    DialogPopup: [0.26, 0.54]
    Drawer.Content: [0.26, 0.60]
    CheckboxGroup: [0.19, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverPopup](base-ui-react-popoverpopup.md) | @base-ui/react | React | 80.6 | Both can carry a description, respond to keys, carry a label and show content. | Only this one can be hidden. Not found in this one: what it is for. |
| [RadioGroup](../rhodist-pilot-headlessui/headlessui-vue-radiogroup.md) | @headlessui/vue | Vue | 82.3 | Both can carry a description, respond to keys, carry a label and show content. | Only this one can be hidden. Not found in this one: what it is for. |
| [WaCheckboxGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-wacheckboxgroup.md) | @awesome.me/webawesome | Lit | 78.5 | Both can carry a description, be hidden, carry a label and show content. | Only this one can respond to keys. Only WaCheckboxGroup has text in a group and room for content in a group. Not found in this one: what it is for. |
| [AlertDialog.Content](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-content.md) | @spark-ui/components | React | 77.4 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in this one: what it is for. |
| [Dialog.Content](../rhodist-pilot-spark-web/spark-ui-components-dialog-content.md) | @spark-ui/components | React | 81.6 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in this one: what it is for. |
| [DialogPopup](base-ui-react-dialogpopup.md) | @base-ui/react | React | 77.3 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in either: what it is for. |
| [Drawer.Content](../rhodist-pilot-spark-web/spark-ui-components-drawer-content.md) | @spark-ui/components | React | 81.0 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in this one: what it is for. |
| [CheckboxGroup](../rhodist-pilot-spark-web/spark-ui-components-checkboxgroup.md) | @spark-ui/components | React | 83.2 | Both can carry a description, carry a label and show content. | Only this one can respond to keys and be hidden. Only CheckboxGroup has room for content in a group. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
