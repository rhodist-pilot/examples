---
component: ant-design/x#es/attachments/index.js:Attachments
name: Attachments
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 62.8
dimensions:
  accessibility: null
  api-design: 0.5833
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.4462
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - required-input-defaults
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - react-component/tooltip#es/Tooltip.js:Tooltip
  - react-component/tabs#es/Tabs.js:Tabs
  - ant-design/x#es/prompts/index.js:Prompts
  - react-component/listy#es/VirtualList/index.js:VirtualListWithRef
  - react-component/dialog#es/Dialog/Content/index.js:Content
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 9408c0167541
---

# Attachments

[← all components](../../README.md) · 62.8 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Attachments
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Attachments"]{1.000, 0.583, 0.143, 0.000, 0.500, 0.938, 1.000, 1.000, 0.446, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 58%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 45%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rootClassName, className, style, items, children, getDropContainer, placeholder, onChange, onRemove, overflow, disabled, maxCount, classNames, styles. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, rootClassName, className, style, items, children, getDropContainer, placeholder, onChange, onRemove, overflow, disabled, maxCount, classNames, styles. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 23% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'rootClassName', 'className', 'style', 'items', 'placeholder', 'onRemove', 'overflow', 'disabled', 'maxCount', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 27% | The component delivers 274.9 KB of code from outside its repository, most of it from @ant-design/cssinjs, @ant-design/icons, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Bundle size | Performance | 27% | Raw bundle is 75394 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
AttachmentContext.Provider  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AttachmentContext.Provider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Attachments
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Attachments: [0.93, 0.50] radius: 8, color: #1a7f37
    Tooltip: [0.82, 0.81]
    Tabs: [0.71, 0.65]
    Prompts: [0.58, 0.25]
    VirtualListWithRef: [0.29, 0.10]
    Content: [0.28, 0.15]
    MotionTreeNode: [0.19, 0.34]
    NumberFieldScrubArea: [0.16, 0.70]
    MeterRoot +1 tied: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.30 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.31 | 1 | [Prompts](ant-design-x-prompts.md) |
| 0.32 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.32 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.32 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.32 | 1 | [NumberFieldScrubArea](../mui-base-ui/base-ui-react-numberfieldscrubarea.md) |
| 0.33 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.33 | 1 | [ToastRoot](../mui-base-ui/base-ui-react-toastroot.md) |
| 0.33 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.33 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.33 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.33 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.33 | 1 | [ForwardSystemBubble](ant-design-x-forwardsystembubble.md) |
| 0.33 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.34 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.34 | 1 | [ForwardDividerBubble](ant-design-x-forwarddividerbubble.md) |
| 0.34 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.34 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |
| 0.34 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.34 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.35 | 1 | [ScrollAreaViewport](../mui-base-ui/base-ui-react-scrollareaviewport.md) |
| 0.35 | 1 | [ToolbarButton](../mui-base-ui/base-ui-react-toolbarbutton.md) |
| 0.35 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.35 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.35 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |
| 0.35 | 1 | [Form](../mui-base-ui/base-ui-react-form.md) |
| 0.35 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.35 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.35 | 1 | [Mermaid](ant-design-x-mermaid.md) |
| 0.35 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.35 | 1 | [SelectValue](../mui-base-ui/base-ui-react-selectvalue.md) |
| 0.35 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.35 | 1 | [Welcome](ant-design-x-welcome.md) |
| 0.35 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.35 | 1 | [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) |
| 0.35 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.35 | 1 | [Input](../react-component-select/rc-component-select-input.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/attachments/index.js`
- Read on 2026-12-02
- Fingerprint `9408c0167541`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
