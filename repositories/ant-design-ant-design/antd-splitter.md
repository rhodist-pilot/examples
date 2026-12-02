---
component: ant-design/ant-design#components/splitter/Splitter.tsx:Splitter
name: Splitter
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 74.22
dimensions:
  accessibility: 1
  api-design: 0.42
  code-quality: 0.9132
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0.0702
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - pluralization
  - required-input-defaults
  - simple-functions
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - react-component/notification#es/Notifications.js:Notifications
  - react-component/tabs#es/Tabs.js:Tabs
  - react-component/collapse#es/Collapse.js:Collapse
  - ant-design/x#es/conversations/index.js:Conversations
  - xyflow/xyflow#dist/esm/index.js:NodeResizeControl
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b96f92770cf2
---

# Splitter

[← all components](../../README.md) · 74.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Splitter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Splitter"]{1.000, 1.000, 0.420, 0.143, 0.769, 0.500, 0.913, 1.000, 0.800, 0.070, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 42%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 91% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 7%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, classNames, collapsible, style, styles, layout, orientation, vertical, children, destroyOnHidden, draggerIcon, collapsibleIcon, rootClassName, onDraggerDoubleClick, onResizeStart, onResize, onResizeEnd, lazy. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, classNames, collapsible, style, styles, layout, orientation, vertical, children, destroyOnHidden, draggerIcon, collapsibleIcon, rootClassName, onDraggerDoubleClick, onResizeStart, onResize, onResizeEnd, lazy. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Missing required inputs | Resilience & Error Handling | 21% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'classNames', 'style', 'styles', 'layout', 'orientation', 'vertical', 'children', 'destroyOnHidden', 'draggerIcon', 'collapsibleIcon', 'rootClassName', 'onDraggerDoubleClick', 'lazy', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 45% | No function in the component is too complex to follow. | The most complex function scores 21 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ResizeObserver
└─ div                text from i18n
   ├─ React.Fragment  text from prop  ·  for each item
   └─ div             when isNumber(…) is true  ·  aria-hidden="true"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| React.Fragment | `react` | _not audited_ |
| ResizeObserver | `@rc-component/resize-observer` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Folder](../ant-design-x/ant-design-x-folder.md) | 59.0 |

## How it compares

```mermaid
quadrantChart
    title Splitter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Splitter: [0.93, 0.50] radius: 8, color: #1a7f37
    Notifications: [0.82, 0.27]
    Tabs: [0.53, 0.35]
    Collapse: [0.52, 0.23]
    Conversations: [0.51, 0.23]
    NodeResizeControl: [0.35, 0.10]
    ForwardBubbleList: [0.35, 0.27]
    FixedHolder: [0.11, 0.23]
    VirtualListWithRef: [0.08, 0.19]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [Notifications](../react-component-notification/rc-component-notification-notifications.md) |
| 0.40 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.40 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.40 | 1 | [Conversations](../ant-design-x/ant-design-x-conversations.md) |
| 0.40 | 1 | [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) |
| 0.40 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.41 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.41 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.41 | 1 | [Handles](../react-component-slider/rc-component-slider-handles.md) |
| 0.41 | 1 | [ResponseBodyLine](../react-component-table/rc-component-table-responsebodyline.md) |
| 0.41 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.41 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.41 | 1 | [ResizableTableContainer](../leboncoin-spark-web/spark-ui-components-resizabletablecontainer.md) |
| 0.41 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.42 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.42 | 1 | [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) |
| 0.42 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.42 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.43 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.43 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.43 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.43 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.43 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.43 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.43 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.43 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.44 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.44 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.44 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.44 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.44 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.44 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.44 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.44 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.44 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.44 | 1 | [Tour](antd-tour.md) |
| 0.44 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.44 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.44 | 1 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/splitter/Splitter.tsx`
- Read on 2026-12-02
- Fingerprint `b96f92770cf2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
