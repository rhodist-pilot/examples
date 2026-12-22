---
name: FloatButtonGroup
repository: rhodist-pilot/ant-design
source: components/float-button/FloatButtonGroup.tsx
framework: React
written or installed: written
owner: none
score: 72.95
findings:
  - accessibility tests
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FloatButtonGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FloatButtonGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FloatButtonGroup"]{1.0000, 1.0000, 0.6389, 0.2143, 0.6769, 0.5000, 0.7917, 1.0000, 0.0000, 0.2917, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles, trigger, open, onOpenChange, closeIcon, children, placement, prefixCls, className, rootClassName, style, icon, description, content, type, shape, tooltip, href, target, badge, disabled, htmlType, aria-label, onClick. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 17 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 232957 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 33237 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 465.3 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: closeIcon (slot), icon (slot), description (slot), content (slot). _Effort: large._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `FloatButtonGroup.tsx:180`: React Hook useEffect has a missing dependency: 'triggerOpen'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["FloatButtonGroup"]
  p1["FloatButton"] --> c
  p2["GroupContext.Provider"] --> c
  c --> u0["PurePanel"]
```

**Components built on FloatButtonGroup**

- [PurePanel](antd-components-float-button-purepanel-purepanel.md)

## Similarity

```mermaid
quadrantChart
    title FloatButtonGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FloatButtonGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    PurePanel: [0.68, 0.42]
    BackTop: [0.66, 0.58]
    FloatButton: [0.66, 0.66]
    Button: [0.60, 0.70]
    ActionButton · ant-design/x: [0.59, 0.57]
    ActionButton · antd: [0.59, 0.60]
    ClearButton: [0.59, 0.55]
    ConfirmCancelBtn: [0.59, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PurePanel](antd-components-float-button-purepanel-purepanel.md) | antd | React | 68.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [BackTop](antd-components-float-button-backtop-backtop.md) | antd | React | 77.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover. Not found in this one: what it is for. |
| [FloatButton](antd-floatbutton.md) | antd | React | 82.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover. Not found in this one: what it is for. |
| [Button](antd-button.md) | antd | React | 84.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in this one: what it is for. |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in this one: what it is for. |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in this one: what it is for. |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in this one: what it is for. |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one can react to hover, and has text that can carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
