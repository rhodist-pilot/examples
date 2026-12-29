---
name: Composite
repository: floating-ui/floating-ui
source: dist/floating-ui.react.mjs
framework: React
written or installed: installed
author: atomiks
score: 83.98
findings:
  - composed content
  - empty state handling
  - few todos
  - import hygiene
  - input defaults
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
very similar components: none
component version: 0.26.16
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Composite

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Composite
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Composite"]{1.0000, 0.9286, 1.0000, 1.0000, 0.4833, 1.0000, 0.8000, 0.5111, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 160 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 3945 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 77 errors. Fix each one. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 77</summary>

  - `floating-ui.react.mjs:50`: Do not use `new Array(singleArgument)`.
  - `floating-ui.react.mjs:107`: Expected expression to be used
  - `floating-ui.react.mjs:133`: Expected expression to be used
  - `floating-ui.react.mjs:159`: Expected expression to be used
  - `floating-ui.react.mjs:182`: Expected expression to be used
  - `floating-ui.react.mjs:307`: Expected expression to be used
  - `floating-ui.react.mjs:490`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:576`: Expected expression to be used
  - `floating-ui.react.mjs:577`: Expected expression to be used
  - `floating-ui.react.mjs:613`: Expected expression to be used
  - `floating-ui.react.mjs:614`: Expected expression to be used
  - `floating-ui.react.mjs:622`: '\_extends' is a function.
  - `floating-ui.react.mjs:670`: Do not use `new Array(singleArgument)`.
  - `floating-ui.react.mjs:676`: Expected expression to be used
  - `floating-ui.react.mjs:682`: Do not use `new Array(singleArgument)`.
  - `floating-ui.react.mjs:688`: Expected expression to be used
  - `floating-ui.react.mjs:796`: Expected expression to be used
  - `floating-ui.react.mjs:839`: Expected expression to be used
  - `floating-ui.react.mjs:841`: Expected expression to be used
  - `floating-ui.react.mjs:1097`: Expected expression to be used
  - `floating-ui.react.mjs:1111`: Expected expression to be used
  - `floating-ui.react.mjs:1112`: Expected expression to be used
  - `floating-ui.react.mjs:1113`: Expected expression to be used
  - `floating-ui.react.mjs:1119`: Expected expression to be used
  - `floating-ui.react.mjs:1120`: Expected expression to be used
  - `floating-ui.react.mjs:1121`: Expected expression to be used
  - `floating-ui.react.mjs:1126`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:1126`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:1172`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:1172`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:1435`: Expected expression to be used
  - `floating-ui.react.mjs:1566`: 'timeoutId' is always 'undefined' because it's never assigned.
  - `floating-ui.react.mjs:1569`: Expected expression to be used
  - `floating-ui.react.mjs:1621`: Expected expression to be used
  - `floating-ui.react.mjs:1702`: React Hook useEffect has missing dependencies: 'focusManagerState', and 'focusManagerState.modal'
  - `floating-ui.react.mjs:1724`: React Hook useEffect has a complex expression in the dependency array.
  - `floating-ui.react.mjs:1741`: Expected expression to be used
  - `floating-ui.react.mjs:1744`: Expected expression to be used
  - `floating-ui.react.mjs:1756`: Expected expression to be used
  - `floating-ui.react.mjs:1759`: Expected expression to be used
  - `floating-ui.react.mjs:1760`: Expected expression to be used
  - `floating-ui.react.mjs:1926`: Expected expression to be used
  - `floating-ui.react.mjs:1930`: Expected expression to be used
  - `floating-ui.react.mjs:2094`: Expected expression to be used
  - `floating-ui.react.mjs:2097`: Expected expression to be used
  - `floating-ui.react.mjs:2113`: Expected expression to be used
  - `floating-ui.react.mjs:2116`: Expected expression to be used
  - `floating-ui.react.mjs:2450`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2486`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2579`: Expected expression to be used
  - `floating-ui.react.mjs:2581`: Expected expression to be used
  - `floating-ui.react.mjs:2679`: Expected expression to be used
  - `floating-ui.react.mjs:2681`: Expected expression to be used
  - `floating-ui.react.mjs:2693`: Expected expression to be used
  - `floating-ui.react.mjs:2694`: Expected expression to be used
  - `floating-ui.react.mjs:2719`: Expected expression to be used
  - `floating-ui.react.mjs:2720`: Expected expression to be used
  - `floating-ui.react.mjs:2725`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2725`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2725`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2725`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2755`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2783`: Expected expression to be used
  - `floating-ui.react.mjs:2801`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2997`: Catch parameter 'e' is caught but never used.
  - `floating-ui.react.mjs:3080`: Expected expression to be used
  - `floating-ui.react.mjs:3083`: Do not use `new Array(singleArgument)`.
  - `floating-ui.react.mjs:3235`: Expected expression to be used
  - `floating-ui.react.mjs:3269`: Expected expression to be used
  - `floating-ui.react.mjs:3446`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:3446`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:3614`: Expected expression to be used
  - `floating-ui.react.mjs:3676`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:4054`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:4054`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:4206`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:4241`: Functions returned from `useEffectEvent` must not be included in the dependency array.

  </details>
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 144.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeContext.Provider"] --> c["Composite"]
  p1["FloatingList"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Composite
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Composite: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.51, 0.27]
    AlertDialogFlowRow: [0.51, 0.14]
    AlertDialogImpl: [0.51, 0.14]
    ContextMenuArea: [0.51, 0.57]
    DatePickerDialog: [0.51, 0.29]
    DockedSearchBar: [0.51, 0.43]
    Field: [0.51, 0.32]
    FloatingOverlay: [0.51, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](../compose-material3/material3-alertdialogcontent.md) | material3 | Jetpack Compose | 70.3 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. Not found in AlertDialogContent: what it is for. |
| [AlertDialogFlowRow](../compose-material3/material3-alertdialogflowrow.md) | material3 | Jetpack Compose | 62.5 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. Not found in AlertDialogFlowRow: what it is for. |
| [AlertDialogImpl](../compose-material3/material3-alertdialogimpl.md) | material3 | Jetpack Compose | 62.5 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. |
| [ContextMenuArea](../compose-foundation/foundation-compose-foundation-contextmenu-contextmenuarea-a766ac9f-contextmenuarea.md) | foundation | Jetpack Compose | 88.1 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. Not found in ContextMenuArea: what it is for. |
| [DatePickerDialog](../compose-material3/material3-datepickerdialog.md) | material3 | Jetpack Compose | 71.5 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. |
| [DockedSearchBar](../compose-material3/material3-dockedsearchbar.md) | material3 | Jetpack Compose | 79.6 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. |
| [Field](../rhodist-pilot-headlessui/headlessui-react-field.md) | @headlessui/react | React | 73.2 | Both can appear elsewhere on the page and show content. | Not found in either: what it is for and what it is made of. |
| [FloatingOverlay](floating-ui-react-floatingoverlay.md) | @floating-ui/react | React | 90.4 | Both can appear elsewhere on the page and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
