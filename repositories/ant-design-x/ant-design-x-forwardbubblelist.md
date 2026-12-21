---
name: ForwardBubbleList
repository: ant-design/x
source: es/bubble/BubbleList.js
framework: React
written or installed: installed
owner: none
score: 67.18
findings:
  - component description
  - composed content
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ForwardBubbleList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ForwardBubbleList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ForwardBubbleList"]{1.0000, 0.8958, 0.0571, 0.5000, 0.8917, 1.0000, 0.0000, 0.2222, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, styles, classNames, rootClassName, items, autoScroll, className, style, onScroll. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 174.0 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 59258 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `BubbleList.js:33`: React Hook useCallback has a missing dependency: 'bubblesRef'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BubbleContext.Provider"] --> c["ForwardBubbleList"]
  p1["BubbleListItem"] --> c
  p2["MemoedBubble"] --> c
  p3["MemoedDividerBubble"] --> c
  p4["MemoedSystemBubble"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ForwardBubbleList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ForwardBubbleList: [0.93, 0.50] radius: 8, color: #1a7f37
    Header: [0.29, 0.54]
    ListyWithForwardRef: [0.29, 0.49]
    RawListWithRef: [0.29, 0.55]
    VirtualList: [0.29, 0.42]
    PrimaryScrollableTabRow: [0.26, 0.60]
    ScrollableTabRowImpl: [0.26, 0.44]
    SecondaryScrollableTabRow: [0.26, 0.60]
    AllComponentsShowcase: [0.26, 0.22]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Header](../rhodist-pilot-naive-ui/naive-ui-header.md) | naive-ui | Vue | 69.3 | Both can scroll, appear only sometimes and show content. | Only Header has a row group in a table and a row in a row group. Not found in this one: what it is for. |
| [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) | @rc-component/listy | React | 66.4 | Both can scroll, appear only sometimes and show content. | Not found in either: what it is for. |
| [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) | @rc-component/listy | React | 70.5 | Both can scroll, appear only sometimes and show content. | Not found in either: what it is for. |
| [VirtualList](../vueuc/vueuc-virtuallist.md) | vueuc | Vue | 62.5 | Both can scroll, appear only sometimes and show content. | Not found in either: what it is for. |
| [PrimaryScrollableTabRow](../compose-material3/material3-primaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [ScrollableTabRowImpl](../compose-material3/material3-scrollabletabrowimpl.md) | material3 | Jetpack Compose | 63.7 | Both can scroll and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [SecondaryScrollableTabRow](../compose-material3/material3-secondaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [AllComponentsShowcase](../rhodist-pilot-spark-android/catalog-allcomponentsshowcase.md) | catalog | Jetpack Compose | 50.2 | Both can scroll. | Only this one can appear only sometimes and show content. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
