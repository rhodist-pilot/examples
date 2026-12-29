---
name: VerticalDragHandle
repository: compose/material3
source: commonMain/androidx/compose/material3/DragHandle.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 88.53
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - simple functions
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# VerticalDragHandle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VerticalDragHandle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["VerticalDragHandle"]{1.0000, 0.9600, 0.5714, 0.5477, 0.9875, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title VerticalDragHandle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VerticalDragHandle: [0.93, 0.50] radius: 8, color: #1a7f37
    Handle: [0.26, 0.17]
    NzSubmenuNoneInlineChild: [0.26, 0.30]
    Toaster: [0.23, 0.13]
    NzDropdownMenu: [0.20, 0.28]
    ScrollBar: [0.18, 0.17]
    Countdown: [0.18, 0.23]
    NzMessage: [0.18, 0.24]
    NzMessageContainer: [0.18, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Handle](../rhodist-pilot-spark-android/spark-handle.md) | spark | Jetpack Compose | 68.9 | Both can react to hover. | Not found in either: what it is for. |
| [NzSubmenuNoneInlineChild](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsubmenunoneinlinechild.md) | ng-zorro-antd | Angular | 76.4 | Both can react to hover. | Only NzSubmenuNoneInlineChild can show content. Not found in either: what it is for. |
| [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) | react-hot-toast | React | 66.5 | Both can react to hover. | Only Toaster can appear only sometimes and show content. Not found in either: what it is for. |
| [NzDropdownMenu](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) | ng-zorro-antd | Angular | 75.1 | Both can react to hover. | Only NzDropdownMenu can appear only sometimes and show content. Not found in either: what it is for. |
| [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) | @rc-component/virtual-list | React | 68.7 | Both can react to hover. | Only ScrollBar can be pressed. Not found in either: what it is for. |
| [Countdown](../rhodist-pilot-ant-design/antd-countdown.md) | antd | React | 72.2 | Both can react to hover. | Only Countdown can appear only sometimes, has text that can show content, and has a list item in a list. Not found in either: what it is for. |
| [NzMessage](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover. | Only NzMessage can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [NzMessageContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover. | Only NzMessageContainer can appear only sometimes, and has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
