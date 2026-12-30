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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: index, active, draggerStyle, draggerClassName, prefixCls, rootPrefixCls, resizable, startCollapsible, endCollapsible, draggerIcon, collapsibleIcon, showStartCollapsibleIcon, showEndCollapsibleIcon, onDraggerDoubleClick, onOffsetStart, onOffsetUpdate, onOffsetEnd, onCollapse, vertical, ariaNow, ariaMin, ariaMax, lazy, containerSize. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 192.9 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 50.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 24 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 34 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 304 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `SplitBar.tsx:186`: React Hook useLayoutEffect has missing dependencies: 'onOffsetEnd', 'onOffsetUpdate', 'handleLazyEnd', and 'handleLazyMove'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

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
    MenuSeparator: [0.30, 0.28]
    Separator: [0.30, 0.67]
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
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 60.7 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can be disabled, be pressed and keep a value within limits. Only MenuSeparator has a separator that can show content. |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 84.3 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can be disabled, be pressed and keep a value within limits. Only Separator has a separator that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
