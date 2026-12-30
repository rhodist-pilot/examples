---
name: Alert
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/ui/alert/alert.svelte
framework: Svelte
written or installed: written
owner: none
score: 67.41
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Alert

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Alert
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Alert"]{1.0000, 1.0000, 0.6667, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.3333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: variant, class, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Bundle size.** The component's code is 212.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 26.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 219.0 KB of code from outside its repository, mostly from tailwind-variants, tailwind-merge, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Alert
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Alert · docs: [0.93, 0.50] radius: 8, color: #1a7f37
    NzFormControl: [0.53, 0.60]
    Alert · antd: [0.20, 0.77]
    Alert.ErrorBoundary: [0.20, 0.38]
    Alert · fixture/feature-vue-jsx: [0.20, 0.85]
    TextField: [0.12, 0.80]
    ToastViewport: [0.06, 0.67]
    ToastProvider: [0.04, 0.69]
    SingleColorSlider: [0.03, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzFormControl](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzformcontrol.md) | ng-zorro-antd | Angular | 73.4 | Both have an alert that can show content. | Only this one has room for content in an alert. Only NzFormControl can appear only sometimes, and has room for content. Not found in NzFormControl: what it is for. |
| [Alert · antd](../rhodist-pilot-ant-design/antd-alert.md) | antd | React | 83.4 | Both are alerts. Both can show content, and have an alert. | Only this one has an alert that can show content, and has room for content in an alert. Only Alert · antd has an alert that can react to hover and be pressed, and has a button that can be disabled. |
| [Alert.ErrorBoundary](../rhodist-pilot-ant-design/antd-alert-errorboundary.md) | antd | React | 60.1 | Both are alerts. Both can show content, and have an alert. | Only this one has an alert that can show content, and has room for content in an alert. Only Alert.ErrorBoundary has an alert that can react to hover and be pressed, and has a button that can be disabled. |
| [Alert · @fixture/feature-vue-jsx](../rhodist-pilot-known-components/fixture-feature-vue-jsx-alert.md) | @fixture/feature-vue-jsx | Vue | 88.2 | Both are alerts. Both can show content, and have an alert. | Only this one has an alert that can show content, and has room for content in an alert. Only Alert · @fixture/feature-vue-jsx has an alert that can announce changes, and has a button that can respond to keys and carry a label. |
| [TextField](../rhodist-pilot-acme-design-system/acme-react-textfield.md) | @acme/react | React | 85.1 | Both have an alert that can show content. | This one is an alert and TextField is a text field. Only this one has room for content in an alert. Only TextField has a text field that can be required, carry a description and be marked invalid. |
| [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) | @base-ui/react | React | 77.4 | Both can show content, and have an alert. | This one is an alert and ToastViewport is a region. Only this one has room for content in an alert. Only ToastViewport has a region that can react to focus, react to hover and be pressed. |
| [ToastProvider](../rhodist-pilot-spark-web/spark-ui-components-toastprovider.md) | @spark-ui/components | React | 78.6 | Both can show content, and have an alert. | This one is an alert and ToastProvider is a region. Only this one has room for content in an alert. Only ToastProvider has a region that can react to focus, react to hover and be pressed. |
| [SingleColorSlider](../rhodist-pilot-ant-design/antd-singlecolorslider.md) | antd | React | 64.0 | Both can show content. | Not found in SingleColorSlider: what it is for and what it is made of. |
