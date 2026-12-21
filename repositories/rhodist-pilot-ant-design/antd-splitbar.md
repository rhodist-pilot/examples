---
name: SplitBar
repository: rhodist-pilot/ant-design
source: components/splitter/SplitBar.tsx
framework: React
written or installed: written
owner: none
score: 73.91
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SplitBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SplitBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SplitBar"]{0.8636, 1.0000, 0.5714, 0.2143, 0.7692, 0.5000, 0.6656, 1.0000, 1.0000, 0.8333, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: index, active, draggerStyle, draggerClassName, prefixCls, rootPrefixCls, resizable, startCollapsible, endCollapsible, draggerIcon, collapsibleIcon, showStartCollapsibleIcon, showEndCollapsibleIcon, onDraggerDoubleClick, onOffsetStart, onOffsetUpdate, onOffsetEnd, onCollapse, vertical, ariaNow, ariaMin, ariaMax, lazy, containerSize. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 192.9 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 50354 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 24 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 34. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 304 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `SplitBar.tsx:186`: React Hook useLayoutEffect has missing dependencies: 'onOffsetEnd', 'onOffsetUpdate', 'handleLazyEnd', and 'handleLazyMove'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SplitBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SplitBar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSplitterBar: [0.43, 0.47]
    WaSplitPanel: [0.42, 0.50]
    ContextMenuSeparator: [0.30, 0.45]
    DropdownMenuSeparator: [0.30, 0.47]
    Menu.Separator: [0.30, 0.47]
    MenubarSeparator: [0.30, 0.43]
    MenuSeparator: [0.30, 0.27]
    Separator: [0.30, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSplitterBar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsplitterbar.md) | ng-zorro-antd | Angular | 72.4 | Both are separators. Both can be pressed, and have a separator that can keep a value within limits and hold a value. | Only this one has a separator that can be disabled and run in a set direction, and has a button that can respond to keys. |
| [WaSplitPanel](../rhodist-pilot-webawesome/awesome-me-webawesome-wasplitpanel.md) | @awesome.me/webawesome | Lit | 74.2 | Both are separators. Both can respond to keys, and have a separator that can be pressed, keep a value within limits and hold a value. | Only this one has a separator that can be disabled and run in a set direction, and has a button that can respond to keys. Only WaSplitPanel has a separator that can take focus, respond to keys and carry a label. |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can be disabled, be pressed and keep a value within limits. Only ContextMenuSeparator has a separator that can show content. |
| [DropdownMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can be disabled, be pressed and keep a value within limits. Only DropdownMenuSeparator has a separator that can show content. |
| [Menu.Separator](../rhodist-pilot-spark-web/spark-ui-components-menu-separator.md) | @spark-ui/components | React | 72.4 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can be disabled, be pressed and keep a value within limits. Only Menu.Separator has a separator that can show content. |
| [MenubarSeparator](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can be disabled, be pressed and keep a value within limits. Only MenubarSeparator has a separator that can show content. |
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 59.9 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can be disabled, be pressed and keep a value within limits. Only MenuSeparator has a separator that can show content. |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 83.3 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can be disabled, be pressed and keep a value within limits. Only Separator has a separator that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
