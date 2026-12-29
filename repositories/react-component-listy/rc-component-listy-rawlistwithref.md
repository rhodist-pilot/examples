---
name: RawListWithRef
repository: react-component/listy
source: es/RawList/index.js
framework: React
written or installed: installed
owner: none
score: 70.46
findings:
  - component description
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RawListWithRef

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RawListWithRef
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RawListWithRef"]{1.0000, 0.7111, 0.0000, 0.4524, 1.0000, 1.0000, 0.8000, 0.1500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: data, sticky, itemHeight, height, group, scrollWidth, direction, prefixCls, rowKey, classNames, styles, onScroll, itemRender, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: itemRender (slot). Rename them to match. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["GroupHeader"] --> c["RawListWithRef"]
  c --> u0["ListyWithForwardRef"]
```

**Components built on RawListWithRef**

- [ListyWithForwardRef](rc-component-listy-listywithforwardref.md)

## Similarity

```mermaid
quadrantChart
    title RawListWithRef
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RawListWithRef: [0.93, 0.50] radius: 8, color: #1a7f37
    ForwardBubbleList: [0.29, 0.45]
    NzTableInnerScroll: [0.29, 0.41]
    Header: [0.25, 0.48]
    ListyWithForwardRef: [0.25, 0.43]
    VirtualList: [0.25, 0.37]
    PrimaryScrollableTabRow: [0.23, 0.54]
    ScrollableTabRowImpl: [0.23, 0.39]
    SecondaryScrollableTabRow: [0.23, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) | @ant-design/x | React | 67.2 | Both can scroll, appear only sometimes and show content. | Not found in either: what it is for. |
| [NzTableInnerScroll](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztableinnerscroll.md) | ng-zorro-antd | Angular | 65.0 | Both can scroll, appear only sometimes and show content. | Only NzTableInnerScroll has a row group in a table. Not found in either: what it is for. |
| [Header](../rhodist-pilot-naive-ui/naive-ui-header.md) | naive-ui | Vue | 69.3 | Both can scroll, appear only sometimes and show content. | Only Header has a row group in a table and a row in a row group. Not found in this one: what it is for. |
| [ListyWithForwardRef](rc-component-listy-listywithforwardref.md) | @rc-component/listy | React | 66.4 | Both can scroll, appear only sometimes and show content. | Not found in either: what it is for. |
| [VirtualList](../vueuc/vueuc-virtuallist.md) | vueuc | Vue | 62.5 | Both can scroll, appear only sometimes and show content. | Not found in either: what it is for. |
| [PrimaryScrollableTabRow](../compose-material3/material3-primaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [ScrollableTabRowImpl](../compose-material3/material3-scrollabletabrowimpl.md) | material3 | Jetpack Compose | 63.7 | Both can scroll and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [SecondaryScrollableTabRow](../compose-material3/material3-secondaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
