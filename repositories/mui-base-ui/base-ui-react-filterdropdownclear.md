---
name: FilterDropdownClear
repository: mui/base-ui
source: filter-dropdown/clear/FilterDropdownClear.mjs
framework: React
written or installed: installed
author: MUI Team
score: 78.23
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input documentation
  - required input defaults
  - typed inputs
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FilterDropdownClear

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilterDropdownClear
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FilterDropdownClear"]{1.0000, 1.0000, 0.6000, 0.0000, 0.8572, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, disabled, nativeButton. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: render, className, style, disabled, nativeButton. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'render', 'className', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `FilterDropdownClear.mjs:15`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `FilterDropdownClear.mjs:16`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `FilterDropdownClear.mjs:17`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["FilterDropdownClear"] --> u0["MenuClear"]
```

**Components built on FilterDropdownClear**

- [MenuClear](base-ui-react-menuclear.md)

## Similarity

```mermaid
quadrantChart
    title FilterDropdownClear
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilterDropdownClear: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuClear: [0.70, 0.65]
    Combobox.SelectedItems: [0.50, 0.45]
    ComboboxClear: [0.43, 0.66]
    NzInputWrapper: [0.39, 0.45]
    TabsTest: [0.39, 0.37]
    NzModalFooter: [0.38, 0.52]
    ToastClose: [0.38, 0.60]
    DateHeader: [0.36, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuClear](base-ui-react-menuclear.md) | @base-ui/react | React | 87.1 | Both have a button that can be hidden, take focus, show content and be pressed. | Not found in either: what it is for and what it is made of. |
| [Combobox.SelectedItems](../rhodist-pilot-spark-web/spark-ui-components-combobox-selecteditems.md) | @spark-ui/components | React | 75.5 | Both can show content, and have a button that can be hidden, take focus and be pressed. | Only this one has a button that can show content. Only Combobox.SelectedItems can appear only sometimes, has text that can show content, and has an icon that can show content. Not found in this one: what it is for and what it is made of. Not found in Combobox.SelectedItems: what it is for. |
| [ComboboxClear](base-ui-react-comboboxclear.md) | @base-ui/react | React | 87.9 | Both have a button that can take focus, show content and be pressed. | Only this one has a button that can be hidden. Only ComboboxClear can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [NzInputWrapper](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both have a button that can take focus, show content and be pressed. | Only this one has a button that can be hidden. Only NzInputWrapper can appear only sometimes, and has text that can show content. Not found in this one: what it is for and what it is made of. Not found in NzInputWrapper: what it is for. |
| [TabsTest](../rhodist-pilot-bits-ui/tests-tabstest.md) | tests | Svelte | 70.3 | Both have a button that can take focus, show content and be pressed. | Only this one has a button that can be hidden. Only TabsTest can appear only sometimes, and has text that can show content. Not found in this one: what it is for and what it is made of. |
| [NzModalFooter](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalfooter.md) | ng-zorro-antd | Angular | 79.5 | Both have a button that can be hidden, show content and be pressed. | Only this one has a button that can take focus. Only NzModalFooter can appear only sometimes, and has a button that can be disabled. Not found in this one: what it is for and what it is made of. Not found in NzModalFooter: what it is for. |
| [ToastClose](base-ui-react-toastclose.md) | @base-ui/react | React | 84.0 | Both have a button that can be hidden, show content and be pressed. | Only this one has a button that can take focus. Only ToastClose has a button that can react to focus. Not found in this one: what it is for and what it is made of. |
| [DateHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-dateheader.md) | ng-zorro-antd | Angular | 72.0 | Both have a button that can take focus, show content and be pressed. | Only this one has a button that can be hidden. Only DateHeader has a button that can carry a label. Not found in this one: what it is for and what it is made of. Not found in DateHeader: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
