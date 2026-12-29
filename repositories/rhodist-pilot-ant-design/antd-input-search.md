---
name: Input.Search
repository: rhodist-pilot/ant-design
source: components/input/Search.tsx
framework: React
written or installed: written
owner: none
score: 76.42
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
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Input.Search

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input.Search
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Input.Search"]{1.0000, 1.0000, 0.6508, 0.1190, 0.9385, 0.5000, 0.6917, 1.0000, 1.0000, 0.2609, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: inputPrefixCls, onSearch, searchIcon, enterButton, loading, onPressEnter, classNames, styles, rootClassName, size, disabled, status, addonBefore, addonAfter, bordered, variant, prefixCls, className, style, onChange, onCompositionStart, onCompositionEnd, hidden. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Documented states.** States the documentation doesn't show: disabled, loading. Add an example of each one. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 17 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 178.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 487.6 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 25.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: searchIcon (slot), enterButton (slot), addonBefore (slot), addonAfter (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 28 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Search.tsx:161`: Optional chain expressions can return undefined by design: using a non-null assertion is unsafe and wrong.

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Input.Search"]
  p1["Compact"] --> c
  p2["Input"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Input.Search
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input.Search: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.72, 0.64]
    ActionButton · ant-design/x: [0.71, 0.51]
    ActionButton · antd: [0.71, 0.55]
    ClearButton: [0.71, 0.50]
    ConfirmCancelBtn: [0.71, 0.29]
    ConfirmContent: [0.71, 0.41]
    ConfirmOkBtn: [0.71, 0.29]
    Footer: [0.71, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](antd-button.md) | antd | React | 84.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) | @ant-design/x | React | 77.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ActionButton · antd](antd-actionbutton.md) | antd | React | 79.2 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ClearButton](../ant-design-x/ant-design-x-clearbutton.md) | @ant-design/x | React | 76.1 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ConfirmCancelBtn](antd-confirmcancelbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [ConfirmContent](antd-confirmcontent.md) | antd | React | 71.0 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [ConfirmOkBtn](antd-confirmokbtn.md) | antd | React | 63.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [Footer](antd-footer.md) | antd | React | 73.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
