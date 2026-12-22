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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, classNames, styles, components, className, style, container, motion, maxCount, pauseOnHover, stack, onAllRemoved, renderNotifications. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 67.2 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/motion, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Notifications.js:69`: React Hook useEffect has a missing dependency: 'placements'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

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
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
