---
name: CollapsePanel
repository: react-component/collapse
source: es/Panel.js
framework: React
written or installed: installed
owner: none
score: 70.66
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - semantic elements
  - simple functions
  - tree shakability
very similar components: none
component version: 1.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CollapsePanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapsePanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CollapsePanel"]{0.6667, 1.0000, 0.6554, 0.0000, 0.5952, 0.8875, 1.0000, 1.0000, 0.2857, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, header, prefixCls, headerClass, showArrow, className, classNames, style, styles, isActive, openMotion, destroyOnHidden, accordion, forceRender, extra, onItemClick, expandIcon, panelKey, role, collapsible, children. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 15 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 74.8 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/motion, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 21 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: header (slot), extra (slot), expandIcon (slot). _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Panel.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["CollapsePanel"]
  p1["PanelContent"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CollapsePanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapsePanel: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderThumb: [0.44, 0.43]
    RovingFocusGroupItem: [0.41, 0.42]
    ToolbarButton: [0.41, 0.58]
    ToolbarLink: [0.35, 0.58]
    ToggleGroupItem: [0.33, 0.59]
    ToolbarToggleItem: [0.33, 0.53]
    ListItem: [0.29, 0.42]
    UploadList: [0.29, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, and have text that can respond to keys, take focus and show content. | Only this one has text that can be pressed. Not found in either: what it is for. |
| [RovingFocusGroupItem](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has room for content. Only RovingFocusGroupItem has text that can react to focus. Not found in either: what it is for. |
| [ToolbarButton](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 75.5 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has room for content. Only ToolbarButton has text that can react to focus. Not found in this one: what it is for. |
| [ToolbarLink](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarlink.md) | @radix-ui/react-toolbar | React | 75.5 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has room for content. Only ToolbarLink has text that can react to focus, and has a link that can go somewhere. Not found in this one: what it is for. |
| [ToggleGroupItem](../rhodist-pilot-primitives/radix-ui-react-toggle-group-togglegroupitem.md) | @radix-ui/react-toggle-group | React | 76.3 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has room for content. Only ToggleGroupItem has a button that can stay pressed, and has text that can react to focus. Not found in either: what it is for. |
| [ToolbarToggleItem](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbartoggleitem.md) | @radix-ui/react-toolbar | React | 72.4 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has room for content. Only ToolbarToggleItem has a button that can stay pressed, and has text that can react to focus. Not found in this one: what it is for. |
| [ListItem](../rhodist-pilot-ant-design/antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.6 | Both have text that can respond to keys, take focus, be pressed and show content. | Only ListItem has a link that can carry a label and open somewhere else, and has text that can carry a label. Not found in either: what it is for. |
| [UploadList](../rhodist-pilot-ant-design/antd-uploadlist.md) | antd | React | 56.4 | Both have text that can respond to keys, take focus, be pressed and show content. | Only UploadList has a link that can carry a label and open somewhere else, and has text that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
