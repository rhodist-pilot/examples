---
name: CompositeItem
repository: floating-ui/floating-ui
source: dist/floating-ui.react.mjs
framework: React
written or installed: installed
author: atomiks
score: 80.08
findings:
  - component description
  - composed content
  - few todos
  - import hygiene
  - input defaults
  - loading state handling
  - simple functions
  - small files
  - ssr compatibility
very similar components: none
component version: 0.26.16
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CompositeItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CompositeItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["CompositeItem"]{1.0000, 0.8000, 0.5714, 1.0000, 0.4833, 1.0000, 0.7500, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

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

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 144.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CompositeItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CompositeItem: [0.93, 0.50] radius: 8, color: #1a7f37
    BasicAlertDialog: [0.50, 0.52]
    ContextMenu: [0.50, 0.37]
    ContextMenuPopup: [0.50, 0.40]
    DetectClickFromInteractionSource: [0.50, 0.25]
    DialogHost: [0.50, 0.29]
    DockedSearchBarLayout: [0.50, 0.35]
    IconBox: [0.50, 0.32]
    Portal: [0.50, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BasicAlertDialog](../compose-material3/material3-basicalertdialog.md) | material3 | Jetpack Compose | 81.2 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [ContextMenu](../compose-foundation/foundation-contextmenu.md) | foundation | Jetpack Compose | 72.4 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [ContextMenuPopup](../compose-foundation/foundation-contextmenupopup.md) | foundation | Jetpack Compose | 73.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DetectClickFromInteractionSource](../compose-material3/material3-detectclickfrominteractionsource.md) | material3 | Jetpack Compose | 65.0 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DialogHost](../androidx-navigation/navigation-compose-dialoghost.md) | navigation-compose | Jetpack Compose | 67.7 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DockedSearchBarLayout](../compose-material3/material3-dockedsearchbarlayout.md) | material3 | Jetpack Compose | 70.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [IconBox](../compose-foundation/foundation-iconbox.md) | foundation | Jetpack Compose | 69.0 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [Portal](../react-component-util/rc-component-util-portal.md) | @rc-component/util | React | 74.2 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
