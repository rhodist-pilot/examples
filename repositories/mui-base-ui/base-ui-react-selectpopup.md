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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 80. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 372 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `SelectPopup.mjs:44`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectPopup.mjs:45`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectPopup.mjs:46`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 88497 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11275 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 49.4 KB of code from outside its repository, most of it from @floating-ui/dom, @floating-ui/react-dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
