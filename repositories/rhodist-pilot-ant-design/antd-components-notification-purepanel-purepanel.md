---
name: PurePanel
repository: rhodist-pilot/ant-design
source: components/notification/PurePanel.tsx
framework: React
written or installed: written
owner: none
score: 71.85
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PurePanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PurePanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PurePanel"]{1.0000, 0.4167, 0.2143, 0.7800, 0.5000, 0.8917, 1.0000, 0.2667, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, icon, message, title, description, btn, actions, type, role, classNames, styles, closeIcon, className, style, closable. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: icon (slot), message (slot), title (slot), description (slot), btn (slot), actions (slot), closeIcon (slot). _Effort: large._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 89795 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14670 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 362.5 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    Notification: [0.49, 0.58]
    PurePanel · antd: [0.49, 0.43]
    AddButton: [0.48, 0.51]
    PinInputTest: [0.48, 0.57]
    ToggleGroupMultiTest: [0.48, 0.48]
    ToggleGroupTest: [0.48, 0.48]
    Carousel.PageIndicator: [0.42, 0.69]
    ContextMenuForceMountTest: [0.40, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Notification](../react-component-notification/rc-component-notification-notification.md) | @rc-component/notification | React | 76.7 | Both can react to hover, and have a button that can carry a label, show content and be pressed. | Not found in either: what it is for. |
| [PurePanel · antd](antd-components-message-purepanel-purepanel.md) | antd | React | 67.9 | Both can react to hover, and have a button that can carry a label, show content and be pressed. | Not found in either: what it is for. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 72.6 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [PinInputTest](../rhodist-pilot-bits-ui/tests-pininputtest.md) | tests | Svelte | 76.2 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [ToggleGroupMultiTest](../rhodist-pilot-bits-ui/tests-togglegroupmultitest.md) | tests | Svelte | 70.7 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [ToggleGroupTest](../rhodist-pilot-bits-ui/tests-togglegrouptest.md) | tests | Svelte | 70.7 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [Carousel.PageIndicator](../rhodist-pilot-spark-web/spark-ui-components-carousel-pageindicator.md) | @spark-ui/components | React | 83.1 | Both have a button that can carry a label, show content and be pressed. | Only this one can react to hover and appear only sometimes. Only Carousel.PageIndicator has room for content in a button. Not found in this one: what it is for. |
| [ContextMenuForceMountTest](../rhodist-pilot-bits-ui/tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Only ContextMenuForceMountTest has text that can show content, and has text in a main. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
