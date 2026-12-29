---
name: Alert
repository: rhodist-pilot/ant-design
source: components/alert/Alert.tsx
framework: React
written or installed: written
owner: none
score: 82.61
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - small files
  - translatable text
very similar components:
  - Alert.ErrorBoundary
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Alert

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Alert
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Alert"]{1.0000, 1.0000, 0.6190, 0.7325, 0.9077, 0.5000, 0.6883, 1.0000, 0.8000, 0.2000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 20 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 445.9 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 77.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: closeText (slot), title (slot), message (slot), description (slot), afterClose (event), icon (slot), closeIcon (slot), action (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 357 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: style, prefixCls, className, rootClassName, onMouseEnter, onMouseLeave, onClick, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CloseIconNode"] --> c["Alert"]
  p1["CloseOutlined"] --> c
  p2["CSSMotion"] --> c
  p3["IconNode"] --> c
  c --> u0["Alert.ErrorBoundary"]
```

**Components built on Alert**

- [Alert.ErrorBoundary](antd-alert-errorboundary.md)

## Similarity

```mermaid
quadrantChart
    title Alert
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Alert · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Alert.ErrorBoundary: [0.90, 0.12]
    Alert · fixture/feature-vue-jsx: [0.37, 0.59]
    NzSubMenuTitle: [0.29, 0.32]
    Nudger: [0.28, 0.55]
    SparkNudger: [0.28, 0.47]
    Notification: [0.28, 0.40]
    PurePanel · antd: [0.28, 0.25]
    PurePanel · antd: [0.28, 0.32]
```

The most similar is Alert.ErrorBoundary. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Alert.ErrorBoundary](antd-alert-errorboundary.md) | antd | React | 60.1 | Both are alerts. Both have an alert that can react to hover and be pressed, and have a button that can be disabled and show content. | — |
| [Alert · @fixture/feature-vue-jsx](../rhodist-pilot-known-components/fixture-feature-vue-jsx-alert.md) | @fixture/feature-vue-jsx | Vue | 88.2 | Both are alerts. Both have a button that can be pressed, have text that can show content, and have a button in an alert and text in an alert. | Only this one has an alert that can react to hover and be pressed, and has a button that can be disabled. Only Alert · @fixture/feature-vue-jsx has an alert that can announce changes, and has a button that can respond to keys and carry a label. |
| [NzSubMenuTitle](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsubmenutitle.md) | ng-zorro-antd | Angular | 71.7 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only this one has a button that can be disabled, and has a button in an alert. Not found in NzSubMenuTitle: what it is for. |
| [Nudger](../rhodist-pilot-spark-android/spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both can appear only sometimes, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has an alert that can react to hover and be pressed, and has a button that can show content. Only Nudger can take focus, and has a button that can carry a label. Not found in Nudger: what it is for. |
| [SparkNudger](../rhodist-pilot-spark-android/spark-sparknudger.md) | spark | Jetpack Compose | 80.6 | Both can appear only sometimes, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has an alert that can react to hover and be pressed, and has a button that can show content. Only SparkNudger can take focus, and has a button that can carry a label. Not found in SparkNudger: what it is for. |
| [Notification](../react-component-notification/rc-component-notification-notification.md) | @rc-component/notification | React | 76.7 | Both can react to hover and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can be disabled, has text that can show content, and has text in an alert. Only Notification has a button that can carry a label. Not found in Notification: what it is for. |
| [PurePanel · antd](antd-components-message-purepanel-purepanel.md) | antd | React | 67.9 | Both can react to hover and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can be disabled, has text that can show content, and has text in an alert. Only PurePanel · antd has a button that can carry a label. Not found in PurePanel · antd: what it is for. |
| [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) | antd | React | 71.8 | Both can react to hover and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can be disabled, has text that can show content, and has text in an alert. Only PurePanel · antd has a button that can carry a label. Not found in PurePanel · antd: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
