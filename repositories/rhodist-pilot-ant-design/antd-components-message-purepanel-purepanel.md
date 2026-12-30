---
name: PurePanel
repository: rhodist-pilot/ant-design
source: components/message/PurePanel.tsx
framework: React
written or installed: written
owner: none
score: 67.91
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# PurePanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PurePanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PurePanel"]{1.0000, 0.5000, 0.2143, 0.4800, 0.5000, 0.9167, 1.0000, 0.1250, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, content, classNames, styles, type, icon, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot), icon (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 61.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 263.9 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @rc-component/notification. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["PurePanelStyle"] --> c["PurePanel"]
  p1["RcNotification"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PurePanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PurePanel · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Notification: [0.49, 0.65]
    PurePanel · antd: [0.49, 0.57]
    AddButton: [0.48, 0.64]
    PinInputTest: [0.48, 0.64]
    ToggleGroupMultiTest: [0.48, 0.55]
    ToggleGroupTest: [0.48, 0.55]
    Carousel.PageIndicator: [0.42, 0.75]
    ContextMenuForceMountTest: [0.40, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Notification](../react-component-notification/rc-component-notification-notification.md) | @rc-component/notification | React | 76.7 | Both can react to hover, and have a button that can carry a label, show content and be pressed. | Not found in either: what it is for. |
| [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) | antd | React | 71.8 | Both can react to hover, and have a button that can carry a label, show content and be pressed. | Not found in either: what it is for. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 76.2 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [PinInputTest](../rhodist-pilot-bits-ui/tests-pininputtest.md) | tests | Svelte | 76.2 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [ToggleGroupMultiTest](../rhodist-pilot-bits-ui/tests-togglegroupmultitest.md) | tests | Svelte | 70.7 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [ToggleGroupTest](../rhodist-pilot-bits-ui/tests-togglegrouptest.md) | tests | Svelte | 70.7 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [Carousel.PageIndicator](../rhodist-pilot-spark-web/spark-ui-components-carousel-pageindicator.md) | @spark-ui/components | React | 83.1 | Both have a button that can carry a label, show content and be pressed. | Only this one can react to hover and appear only sometimes. Only Carousel.PageIndicator has room for content in a button. Not found in this one: what it is for. |
| [ContextMenuForceMountTest](../rhodist-pilot-bits-ui/tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Only ContextMenuForceMountTest has text that can show content, and has text in a main. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
