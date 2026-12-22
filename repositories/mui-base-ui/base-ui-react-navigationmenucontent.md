---
name: NavigationMenuContent
repository: mui/base-ui
source: navigation-menu/content/NavigationMenuContent.mjs
framework: React
written or installed: installed
author: MUI Team
score: 86.94
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NavigationMenuContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["NavigationMenuContent"]{1.0000, 0.8500, 1.0000, 0.8572, 0.7292, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 25. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 50039 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7048 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeRoot"] --> c["NavigationMenuContent"]
  p1["FloatingNode"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuContent: [0.93, 0.50] radius: 8, color: #1a7f37
    BottomBarPortrait: [0.55, 0.33]
    ExposedDropdownMenuBox: [0.55, 0.51]
    FloatingPortalLite: [0.55, 0.25]
    HoistFormFields: [0.55, 0.12]
    LoadingBarProvider: [0.55, 0.10]
    Notifications: [0.55, 0.29]
    NzCommentAction: [0.55, 0.29]
    PortalDemo: [0.55, 0.08]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BottomBarPortrait](../rhodist-pilot-spark-android/spark-bottombarportrait.md) | spark | Jetpack Compose | 76.5 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [ExposedDropdownMenuBox](../compose-material3/material3-exposeddropdownmenubox.md) | material3 | Jetpack Compose | 87.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [FloatingPortalLite](base-ui-react-floatingportallite.md) | @base-ui/react | React | 71.7 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in FloatingPortalLite: what it is for. |
| [HoistFormFields](../rhodist-pilot-headlessui/headlessui-react-hoistformfields.md) | @headlessui/react | React | 64.1 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in HoistFormFields: what it is for. |
| [LoadingBarProvider](../rhodist-pilot-naive-ui/naive-ui-loadingbarprovider.md) | naive-ui | Vue | 62.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in LoadingBarProvider: what it is for. |
| [Notifications](../react-component-notification/rc-component-notification-notifications.md) | @rc-component/notification | React | 74.4 | Both can appear elsewhere on the page and appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [NzCommentAction](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcommentaction.md) | ng-zorro-antd | Angular | 74.5 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in NzCommentAction: what it is for. |
| [PortalDemo](../rhodist-pilot-bits-ui/docs-portaldemo.md) | docs | Svelte | 61.5 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
