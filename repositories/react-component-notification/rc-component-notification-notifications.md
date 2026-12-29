---
name: Notifications
repository: react-component/notification
source: es/Notifications.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, skyking_H@hotmail.com, hust2012jiangkai@gmail.com
score: 74.43
findings:
  - component description
  - few inputs
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - tree shakability
very similar components: none
component version: 2.1.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Notifications

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Notifications
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Notifications"]{1.0000, 0.7985, 0.0000, 0.6667, 0.9375, 1.0000, 0.4615, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, classNames, styles, components, className, style, container, motion, maxCount, pauseOnHover, stack, onAllRemoved, renderNotifications. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 67.2 KB of code from outside its repository, mostly from @rc-component/util, @rc-component/motion, react-is. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Notifications.js:69`: React Hook useEffect has a missing dependency: 'placements'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NotificationList"] --> c["Notifications"]
```

## Similarity

```mermaid
quadrantChart
    title Notifications
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Notifications: [0.93, 0.50] radius: 8, color: #1a7f37
    BottomBarPortrait: [0.55, 0.53]
    ExposedDropdownMenuBox: [0.55, 0.72]
    FloatingPortalLite: [0.55, 0.45]
    HoistFormFields: [0.55, 0.33]
    LoadingBarProvider: [0.55, 0.31]
    NavigationMenuContent: [0.55, 0.71]
    NzCommentAction: [0.55, 0.50]
    PortalDemo: [0.55, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BottomBarPortrait](../rhodist-pilot-spark-android/spark-bottombarportrait.md) | spark | Jetpack Compose | 76.5 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [ExposedDropdownMenuBox](../compose-material3/material3-exposeddropdownmenubox.md) | material3 | Jetpack Compose | 87.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) | @base-ui/react | React | 71.7 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in FloatingPortalLite: what it is for. |
| [HoistFormFields](../rhodist-pilot-headlessui/headlessui-react-hoistformfields.md) | @headlessui/react | React | 64.1 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in HoistFormFields: what it is for. |
| [LoadingBarProvider](../rhodist-pilot-naive-ui/naive-ui-loadingbarprovider.md) | naive-ui | Vue | 62.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in LoadingBarProvider: what it is for. |
| [NavigationMenuContent](../mui-base-ui/base-ui-react-navigationmenucontent.md) | @base-ui/react | React | 86.9 | Both can appear elsewhere on the page and appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [NzCommentAction](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcommentaction.md) | ng-zorro-antd | Angular | 74.5 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in NzCommentAction: what it is for. |
| [PortalDemo](../rhodist-pilot-bits-ui/docs-portaldemo.md) | docs | Svelte | 61.5 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
