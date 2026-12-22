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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: variant, class, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Bundle size.** The raw bundle is 212371 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 26181 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 219.0 KB of code from outside its repository, most of it from tailwind-variants, tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Alert
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Alert · docs: [0.93, 0.50] radius: 8, color: #1a7f37
    NzFormControl: [0.53, 0.60]
    Alert · antd: [0.20, 0.75]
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
| [Alert · antd](../rhodist-pilot-ant-design/antd-alert.md) | antd | React | 82.6 | Both are alerts. Both can show content, and have an alert. | Only this one has an alert that can show content, and has room for content in an alert. Only Alert · antd has an alert that can react to hover and be pressed, and has a button that can be disabled. |
| [Alert.ErrorBoundary](../rhodist-pilot-ant-design/antd-alert-errorboundary.md) | antd | React | 60.1 | Both are alerts. Both can show content, and have an alert. | Only this one has an alert that can show content, and has room for content in an alert. Only Alert.ErrorBoundary has an alert that can react to hover and be pressed, and has a button that can be disabled. |
| [Alert · @fixture/feature-vue-jsx](../rhodist-pilot-known-components/fixture-feature-vue-jsx-alert.md) | @fixture/feature-vue-jsx | Vue | 88.2 | Both are alerts. Both can show content, and have an alert. | Only this one has an alert that can show content, and has room for content in an alert. Only Alert · @fixture/feature-vue-jsx has an alert that can announce changes, and has a button that can respond to keys and carry a label. |
| [TextField](../rhodist-pilot-acme-design-system/acme-react-textfield.md) | @acme/react | React | 85.1 | Both have an alert that can show content. | This one is an alert and TextField is a text field. Only this one has room for content in an alert. Only TextField has a text field that can be required, carry a description and be marked invalid. |
| [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) | @base-ui/react | React | 77.4 | Both can show content, and have an alert. | This one is an alert and ToastViewport is a region. Only this one has room for content in an alert. Only ToastViewport has a region that can react to focus, react to hover and be pressed. |
| [ToastProvider](../rhodist-pilot-spark-web/spark-ui-components-toastprovider.md) | @spark-ui/components | React | 78.6 | Both can show content, and have an alert. | This one is an alert and ToastProvider is a region. Only this one has room for content in an alert. Only ToastProvider has a region that can react to focus, react to hover and be pressed. |
| [SingleColorSlider](../rhodist-pilot-ant-design/antd-singlecolorslider.md) | antd | React | 64.0 | Both can show content. | Not found in SingleColorSlider: what it is for and what it is made of. |
