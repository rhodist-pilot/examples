---
name: Sources
repository: ant-design/x
source: es/sources/Sources.js
framework: React
written or installed: installed
owner: none
score: 73.05
findings:
  - component description
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - keyboard operability
  - null tolerance
  - pluralization
  - semantic elements
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Sources

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Sources
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Sources"]{0.8077, 1.0000, 0.7764, 0.0000, 0.5000, 0.9167, 1.0000, 0.8000, 0.2353, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, style, styles, className, classNames, rootClassName, inline, items, title, expandIconPosition, onClick, popoverOverlayWidth, activeKey, expanded, onExpand, defaultExpanded, children. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 224.2 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 31693 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: title (slot). _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["Sources"]
  p1["Popover"] --> c
  p2["RightOutlined"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Sources
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Sources: [0.93, 0.50] radius: 8, color: #1a7f37
    Navigation: [0.40, 0.49]
    NzCodeBox: [0.36, 0.29]
    ComponentMeta: [0.35, 0.18]
    NzFloatButtonGroup: [0.35, 0.51]
    NzFloatButton: [0.35, 0.43]
    NzFloatButtonTop: [0.35, 0.30]
    Menu.LinkItem: [0.34, 0.68]
    NzAnchorLink: [0.34, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Navigation](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-navigation.md) | ng-zorro-antd | Angular | 72.6 | Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has an image that can take focus and carry a label, and has room for content in text. Only Navigation has a list that can show content, and has a list in a list item. Not found in this one: what it is for. |
| [NzCodeBox](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcodebox.md) | ng-zorro-antd | Angular | 60.7 | Both can carry a label, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has an image that can take focus, and has a link in a list item and text in a link. Only NzCodeBox can show an image or media, and has a link in a region. Not found in this one: what it is for. |
| [ComponentMeta](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-componentmeta.md) | ng-zorro-antd | Angular | 53.8 | Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a list item that can be pressed, and has an image that can take focus and be pressed. Not found in either: what it is for. |
| [NzFloatButtonGroup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both can carry a label, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a list item that can be pressed, and has an image that can take focus and be pressed. Only NzFloatButtonGroup can react to hover, has a link that can show content, and has a button that can show content. Not found in either: what it is for. |
| [NzFloatButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both can carry a label, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a list item that can be pressed, and has an image that can take focus and be pressed. Only NzFloatButton has a link that can show content, and has a button that can show content. Not found in either: what it is for. |
| [NzFloatButtonTop](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both can carry a label, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a list item that can be pressed, and has an image that can take focus and be pressed. Only NzFloatButtonTop has a link that can show content, and has a button that can show content. Not found in either: what it is for. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a list item that can be pressed, and has an image that can take focus and be pressed. Only Menu.LinkItem has an icon that can show content and draw a picture, and has an icon in a link. Not found in this one: what it is for. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both can carry a label, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a list item that can be pressed, and has an image that can take focus and be pressed. Only NzAnchorLink has a link that can carry a label and show content. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
