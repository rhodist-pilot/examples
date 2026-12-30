---
name: ComboboxList
repository: mui/base-ui
source: combobox/list/ComboboxList.mjs
framework: React
written or installed: installed
author: MUI Team
score: 75.31
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComboboxList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxList"]{0.5000, 1.0000, 0.8333, 0.4286, 0.8572, 0.8542, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 4 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ComboboxList.mjs:23`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxList.mjs:24`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxList.mjs:25`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxList.mjs:57`: React Hook useMemo has a missing dependency: '\_ComboboxCollection'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 23.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeList"] --> c["ComboboxList"]
```

## Similarity

```mermaid
quadrantChart
    title ComboboxList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxList: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectPopup: [0.21, 0.47]
    ComboboxChip: [0.17, 0.62]
    Command: [0.16, 0.51]
    SliderThumb: [0.16, 0.35]
    SelectList: [0.16, 0.61]
    WaTree: [0.14, 0.44]
    AlertDialogContent: [0.14, 0.55]
    DialogContent: [0.14, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectPopup](base-ui-react-selectpopup.md) | @base-ui/react | React | 73.5 | Both can take several choices, be read-only, respond to keys and show content. | Only this one can take focus and appear only sometimes. Only SelectPopup can scroll. Not found in either: what it is for. |
| [ComboboxChip](base-ui-react-comboboxchip.md) | @base-ui/react | React | 82.5 | Both can be read-only, respond to keys, take focus and show content. | Only this one can take several choices and appear only sometimes. Only ComboboxChip can be disabled. Not found in either: what it is for. |
| [Command](../rhodist-pilot-bits-ui/bits-ui-command.md) | bits-ui | Svelte | 76.2 | Both can respond to keys, take focus, appear only sometimes and show content. | Only this one can take several choices and be read-only. Only Command has room for content in an application, text in an application and room for content in text. Not found in this one: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, take focus, appear only sometimes and show content. | Only this one can take several choices and be read-only. Only SliderThumb has room for content in text. Not found in either: what it is for. |
| [SelectList](base-ui-react-selectlist.md) | @base-ui/react | React | 82.2 | Both can take several choices, be read-only and show content. | Only this one can respond to keys, take focus and appear only sometimes. Only SelectList has a list box that can scroll. Not found in this one: what it is for. |
| [WaTree](../rhodist-pilot-webawesome/awesome-me-webawesome-watree.md) | @awesome.me/webawesome | Lit | 71.7 | Both can take several choices, respond to keys, take focus and show content. | Only this one can be read-only and appear only sometimes. Only WaTree can be pressed, has a tree that can react to focus, and has text that can be hidden. Not found in this one: what it is for. |
| [AlertDialogContent](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both can respond to keys, take focus, appear only sometimes and show content. | Only this one can take several choices and be read-only. Not found in this one: what it is for. |
| [DialogContent](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogcontent.md) | @radix-ui/react-dialog | React | 77.9 | Both can respond to keys, take focus, appear only sometimes and show content. | Only this one can take several choices and be read-only. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
