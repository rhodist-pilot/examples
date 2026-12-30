---
name: Alert.ErrorBoundary
repository: rhodist-pilot/ant-design
source: components/alert/ErrorBoundary.tsx
framework: React
written or installed: written
owner: none
score: 60.1
findings:
  - component description
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - style overrides
  - theme compatibility
  - typography tokens
  - usage examples
  - usage guidance
very similar components:
  - Alert
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Alert.ErrorBoundary

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Alert.ErrorBoundary
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Alert.ErrorBoundary"]{0.2743, 0.5417, 0.2143, 0.8800, 0.5000, 1.0000, 1.0000, 0.2000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: title, message, description, children, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 79.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 445.9 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot), message (slot), description (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Alert"] --> c["Alert.ErrorBoundary"]
```

## Similarity

```mermaid
quadrantChart
    title Alert.ErrorBoundary
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Alert.ErrorBoundary: [0.93, 0.50] radius: 8, color: #1a7f37
    Alert · antd: [0.90, 0.89]
    Alert · fixture/feature-vue-jsx: [0.37, 0.97]
    NzSubMenuTitle: [0.29, 0.69]
    Nudger: [0.28, 0.92]
    SparkNudger: [0.28, 0.84]
    Notification: [0.28, 0.78]
    PurePanel · antd: [0.28, 0.63]
    PurePanel · antd: [0.28, 0.70]
```

The most similar is Alert · antd. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Alert · antd](antd-alert.md) | antd | React | 83.4 | Both are alerts. Both have an alert that can react to hover and be pressed, and have a button that can be disabled and show content. | — |
| [Alert · @fixture/feature-vue-jsx](../rhodist-pilot-known-components/fixture-feature-vue-jsx-alert.md) | @fixture/feature-vue-jsx | Vue | 88.2 | Both are alerts. Both have a button that can be pressed, have text that can show content, and have a button in an alert and text in an alert. | Only this one has an alert that can react to hover and be pressed, and has a button that can be disabled. Only Alert · @fixture/feature-vue-jsx has an alert that can announce changes, and has a button that can respond to keys and carry a label. |
| [NzSubMenuTitle](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsubmenutitle.md) | ng-zorro-antd | Angular | 71.7 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only this one has a button that can be disabled, and has a button in an alert. Not found in NzSubMenuTitle: what it is for. |
| [Nudger](../rhodist-pilot-spark-android/spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both can appear only sometimes, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has an alert that can react to hover and be pressed, and has a button that can show content. Only Nudger can take focus, and has a button that can carry a label. Not found in Nudger: what it is for. |
| [SparkNudger](../rhodist-pilot-spark-android/spark-sparknudger.md) | spark | Jetpack Compose | 80.6 | Both can appear only sometimes, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has an alert that can react to hover and be pressed, and has a button that can show content. Only SparkNudger can take focus, and has a button that can carry a label. Not found in SparkNudger: what it is for. |
| [Notification](../react-component-notification/rc-component-notification-notification.md) | @rc-component/notification | React | 76.7 | Both can react to hover and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can be disabled, has text that can show content, and has text in an alert. Only Notification has a button that can carry a label. Not found in Notification: what it is for. |
| [PurePanel · antd](antd-components-message-purepanel-purepanel.md) | antd | React | 67.9 | Both can react to hover and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can be disabled, has text that can show content, and has text in an alert. Only PurePanel · antd has a button that can carry a label. Not found in PurePanel · antd: what it is for. |
| [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) | antd | React | 71.8 | Both can react to hover and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can be disabled, has text that can show content, and has text in an alert. Only PurePanel · antd has a button that can carry a label. Not found in PurePanel · antd: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
