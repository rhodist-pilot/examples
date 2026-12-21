---
name: Conversations
repository: ant-design/x
source: es/conversations/index.js
framework: React
written or installed: installed
owner: none
score: 75.33
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - simple functions
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Conversations

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Conversations
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Conversations"]{1.0000, 1.0000, 0.7756, 0.0000, 0.5000, 0.8542, 1.0000, 1.0000, 0.2381, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: Creation, prefixCls, shortcutKeys, rootClassName, items, activeKey, defaultActiveKey, onActiveChange, menu, styles, classNames, groupable, className, style, creation. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'Creation', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 233.8 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 52114 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ConversationsItem"] --> c["Conversations"]
  p1["Creation"] --> c
  p2["Divider"] --> c
  p3["GroupTitle"] --> c
  p4["GroupTitleContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Conversations
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Conversations: [0.93, 0.50] radius: 8, color: #1a7f37
    List: [0.51, 0.43]
    NavigationMenuList: [0.51, 0.32]
    NzTimeline: [0.51, 0.39]
    Dropdown.Items: [0.45, 0.52]
    Legend: [0.45, 0.48]
    Ol · docs: [0.45, 0.17]
    Ol · naive-ui: [0.45, 0.46]
    Ul: [0.45, 0.17]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [List](../rhodist-pilot-naive-ui/naive-ui-list.md) | naive-ui | Vue | 71.4 | Both are lists. Both can appear only sometimes, and have a list that can show content. | Only this one has text that can show content, and has a separator in a list and text in a separator. |
| [NavigationMenuList](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both are lists. Both can appear only sometimes, and have a list that can show content. | Only this one has text that can show content, and has a separator in a list and text in a separator. Only NavigationMenuList has room for content. |
| [NzTimeline](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both are lists. Both can appear only sometimes, and have a list that can show content. | Only this one has text that can show content, and has a separator in a list and text in a separator. Only NzTimeline has room for content. |
| [Dropdown.Items](../rhodist-pilot-spark-web/spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both are lists. Both have a list that can show content. | Only this one has text that can show content, and has a separator in a list and text in a separator. |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both are lists. Both have a list that can show content. | Only this one has text that can show content, and has a separator in a list and text in a separator. |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content. | Only this one has text that can show content, and has a separator in a list and text in a separator. |
| [Ol · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content. | Only this one has text that can show content, and has a separator in a list and text in a separator. |
| [Ul](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content. | Only this one has text that can show content, and has a separator in a list and text in a separator. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
