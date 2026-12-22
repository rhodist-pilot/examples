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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, message, description, children, id. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 78997 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 445.9 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 13313 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: title (slot), message (slot), description (slot). _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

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
    Alert · antd: [0.90, 0.88]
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
| [Alert · antd](antd-alert.md) | antd | React | 82.6 | Both are alerts. Both have an alert that can react to hover and be pressed, and have a button that can be disabled and show content. | — |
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
