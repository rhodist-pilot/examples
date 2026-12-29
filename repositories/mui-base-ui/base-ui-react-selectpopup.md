---
name: SelectPopup
repository: mui/base-ui
source: select/popup/SelectPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 73.54
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SelectPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectPopup"]{0.5000, 1.0000, 0.8333, 0.4571, 0.8572, 0.6467, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 80 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 372 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SelectPopup.mjs:44`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectPopup.mjs:45`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectPopup.mjs:46`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 88.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 49.4 KB of code from outside its repository, mostly from @floating-ui/dom, @floating-ui/react-dom, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FloatingFocusManager"] --> c["SelectPopup"]
```

## Similarity

```mermaid
quadrantChart
    title SelectPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectList: [0.32, 0.64]
    ComboboxList: [0.21, 0.53]
    ComboboxChip: [0.12, 0.65]
    ScrollAreaViewport: [0.12, 0.61]
    WaScroller: [0.10, 0.56]
    PrimaryScrollableTabRow: [0.10, 0.49]
    ScrollableTabRowImpl: [0.10, 0.34]
    SecondaryScrollableTabRow: [0.10, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectList](base-ui-react-selectlist.md) | @base-ui/react | React | 82.2 | Both can take several choices, scroll, be read-only and show content. | Only this one can respond to keys. Not found in this one: what it is for. |
| [ComboboxList](base-ui-react-comboboxlist.md) | @base-ui/react | React | 75.3 | Both can take several choices, be read-only, respond to keys and show content. | Only this one can scroll. Only ComboboxList can take focus and appear only sometimes. Not found in either: what it is for. |
| [ComboboxChip](base-ui-react-comboboxchip.md) | @base-ui/react | React | 82.5 | Both can be read-only, respond to keys and show content. | Only this one can take several choices and scroll. Only ComboboxChip can be disabled and take focus. Not found in either: what it is for. |
| [ScrollAreaViewport](base-ui-react-scrollareaviewport.md) | @base-ui/react | React | 80.3 | Both can scroll, respond to keys and show content. | Only this one can take several choices and be read-only. Only ScrollAreaViewport can react to hover and take focus. Not found in either: what it is for. |
| [WaScroller](../rhodist-pilot-webawesome/awesome-me-webawesome-wascroller.md) | @awesome.me/webawesome | Lit | 77.3 | Both can scroll, respond to keys and show content. | Only this one can take several choices and be read-only. Only WaScroller can be hidden, and has a region that can take focus and carry a label. Not found in this one: what it is for. |
| [PrimaryScrollableTabRow](../compose-material3/material3-primaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Only this one can take several choices, be read-only and respond to keys. Not found in either: what it is for. |
| [ScrollableTabRowImpl](../compose-material3/material3-scrollabletabrowimpl.md) | material3 | Jetpack Compose | 63.7 | Both can scroll and show content. | Only this one can take several choices, be read-only and respond to keys. Not found in either: what it is for. |
| [SecondaryScrollableTabRow](../compose-material3/material3-secondaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Only this one can take several choices, be read-only and respond to keys. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
