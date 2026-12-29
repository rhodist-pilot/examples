---
name: RouterView
repository: vuejs/router
source: dist/vue-router.mjs
framework: Vue
written or installed: installed
author: posva13@gmail.com
score: 75.24
findings:
  - component description
  - input documentation
  - loading state handling
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
very similar components: none
component version: 4.6.5
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RouterView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RouterView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["RouterView"]{1.0000, 1.0000, 0.0000, 1.0000, 0.5833, 1.0000, 0.7500, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: name, route. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 126 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1323 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `vue-router.mjs:1066`: Expected expression to be used
  - `vue-router.mjs:1086`: Parameter 'oldName' is declared but never used. Unused parameters should start with a '\_'.

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 90.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 4.3.2 | installed from vuejs/router | 74.3 |

## Similarity

```mermaid
quadrantChart
    title RouterView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RouterView: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonImageView: [0.34, 0.63]
    CdkStep: [0.34, 0.59]
    ConfigProvider: [0.34, 0.27]
    Frozen: [0.34, 0.42]
    ListboxSelectedOption: [0.34, 0.44]
    NzCardTab: [0.34, 0.50]
    NzDescriptionsItem: [0.34, 0.49]
    NzListItemAction: [0.34, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonImageView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonimageview.md) | SparkComponentButton | SwiftUI | 83.1 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [CdkStep](../angular-components/angular-cdk-cdkstep.md) | @angular/cdk | Angular | 80.4 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ConfigProvider](../rhodist-pilot-naive-ui/naive-ui-configprovider.md) | naive-ui | Vue | 61.5 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [Frozen](../rhodist-pilot-headlessui/headlessui-react-frozen.md) | @headlessui/react | React | 70.7 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ListboxSelectedOption](../rhodist-pilot-headlessui/headlessui-react-listboxselectedoption.md) | @headlessui/react | React | 71.7 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzCardTab](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) | ng-zorro-antd | Angular | 75.3 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzDescriptionsItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) | ng-zorro-antd | Angular | 74.4 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzListItemAction](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) | ng-zorro-antd | Angular | 70.6 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
