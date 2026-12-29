---
name: MenuClear
repository: mui/base-ui
source: menu/clear/MenuClear.mjs
framework: React
written or installed: installed
author: MUI Team
score: 87.06
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuClear

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuClear
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["MenuClear"]{1.0000, 0.8333, 1.0000, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 26.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FilterDropdownClear"] --> c["MenuClear"]
```

## Similarity

```mermaid
quadrantChart
    title MenuClear
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuClear: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterDropdownClear: [0.70, 0.38]
    Combobox.SelectedItems: [0.50, 0.31]
    ComboboxClear: [0.43, 0.54]
    NzInputWrapper: [0.39, 0.30]
    TabsTest: [0.39, 0.22]
    NzModalFooter: [0.38, 0.37]
    ToastClose: [0.38, 0.47]
    DateHeader: [0.36, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilterDropdownClear](base-ui-react-filterdropdownclear.md) | @base-ui/react | React | 79.8 | Both have a button that can be hidden, take focus, show content and be pressed. | Not found in either: what it is for and what it is made of. |
| [Combobox.SelectedItems](../rhodist-pilot-spark-web/spark-ui-components-combobox-selecteditems.md) | @spark-ui/components | React | 75.5 | Both can show content, and have a button that can be hidden, take focus and be pressed. | Only this one has a button that can show content. Only Combobox.SelectedItems can appear only sometimes, has text that can show content, and has an icon that can show content. Not found in this one: what it is for and what it is made of. Not found in Combobox.SelectedItems: what it is for. |
| [ComboboxClear](base-ui-react-comboboxclear.md) | @base-ui/react | React | 89.5 | Both have a button that can take focus, show content and be pressed. | Only this one has a button that can be hidden. Only ComboboxClear can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [NzInputWrapper](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both have a button that can take focus, show content and be pressed. | Only this one has a button that can be hidden. Only NzInputWrapper can appear only sometimes, and has text that can show content. Not found in this one: what it is for and what it is made of. Not found in NzInputWrapper: what it is for. |
| [TabsTest](../rhodist-pilot-bits-ui/tests-tabstest.md) | tests | Svelte | 70.3 | Both have a button that can take focus, show content and be pressed. | Only this one has a button that can be hidden. Only TabsTest can appear only sometimes, and has text that can show content. Not found in this one: what it is for and what it is made of. |
| [NzModalFooter](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalfooter.md) | ng-zorro-antd | Angular | 79.5 | Both have a button that can be hidden, show content and be pressed. | Only this one has a button that can take focus. Only NzModalFooter can appear only sometimes, and has a button that can be disabled. Not found in this one: what it is for and what it is made of. Not found in NzModalFooter: what it is for. |
| [ToastClose](base-ui-react-toastclose.md) | @base-ui/react | React | 85.5 | Both have a button that can be hidden, show content and be pressed. | Only this one has a button that can take focus. Only ToastClose has a button that can react to focus. Not found in this one: what it is for and what it is made of. |
| [DateHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-dateheader.md) | ng-zorro-antd | Angular | 72.0 | Both have a button that can take focus, show content and be pressed. | Only this one has a button that can be hidden. Only DateHeader has a button that can carry a label. Not found in this one: what it is for and what it is made of. Not found in DateHeader: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
