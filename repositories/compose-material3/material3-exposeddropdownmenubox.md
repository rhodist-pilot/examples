---
name: ExposedDropdownMenuBox
repository: compose/material3
source: commonMain/androidx/compose/material3/ExposedDropdownMenu.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 87.81
findings:
  - component description
  - few runtime dependencies
  - few todos
  - input naming
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ExposedDropdownMenuBox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ExposedDropdownMenuBox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["ExposedDropdownMenuBox"]{1.0000, 1.0000, 0.9286, 0.5714, 0.5477, 0.7500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **File size.** The component is 1208 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["BackHandler"] --> c["ExposedDropdownMenuBox"]
  p1["OnPlatformWindowBoundsChange"] --> c
  p2["SideEffect"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ExposedDropdownMenuBox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ExposedDropdownMenuBox: [0.93, 0.50] radius: 8, color: #1a7f37
    BottomBarPortrait: [0.55, 0.31]
    FloatingPortalLite: [0.55, 0.23]
    HoistFormFields: [0.55, 0.11]
    LoadingBarProvider: [0.55, 0.08]
    NavigationMenuContent: [0.55, 0.49]
    Notifications: [0.55, 0.28]
    NzCommentAction: [0.55, 0.28]
    PortalDemo: [0.55, 0.06]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BottomBarPortrait](../rhodist-pilot-spark-android/spark-bottombarportrait.md) | spark | Jetpack Compose | 76.5 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) | @base-ui/react | React | 71.7 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in FloatingPortalLite: what it is for. |
| [HoistFormFields](../rhodist-pilot-headlessui/headlessui-react-hoistformfields.md) | @headlessui/react | React | 64.1 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in HoistFormFields: what it is for. |
| [LoadingBarProvider](../rhodist-pilot-naive-ui/naive-ui-loadingbarprovider.md) | naive-ui | Vue | 62.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in LoadingBarProvider: what it is for. |
| [NavigationMenuContent](../mui-base-ui/base-ui-react-navigationmenucontent.md) | @base-ui/react | React | 86.9 | Both can appear elsewhere on the page and appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [Notifications](../react-component-notification/rc-component-notification-notifications.md) | @rc-component/notification | React | 74.4 | Both can appear elsewhere on the page and appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [NzCommentAction](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcommentaction.md) | ng-zorro-antd | Angular | 74.5 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in NzCommentAction: what it is for. |
| [PortalDemo](../rhodist-pilot-bits-ui/docs-portaldemo.md) | docs | Svelte | 61.5 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
