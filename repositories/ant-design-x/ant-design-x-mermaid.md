---
component: ant-design/x#es/mermaid/Mermaid.js:Mermaid
name: Mermaid
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 58.23
dimensions:
  accessibility: null
  api-design: 0.4833
  code-quality: 0.7353
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.7
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - no-direct-markup
  - simple-functions
  - ssr-compatibility
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/splitter/Panel.tsx:InternalPanel
  - react-component/collapse#es/PanelContent.js:PanelContent
  - react-component/listy#es/GroupHeader.js:GroupHeaderWithRef
  - mui/base-ui#tabs/indicator/TabsIndicator.mjs:TabsIndicator
  - react-component/listy#es/RawList/index.js:RawListWithRef
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 9f77c0712afd
---

# Mermaid

[← all components](../../README.md) · 58.2 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Mermaid
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Mermaid"]{1.000, 0.483, 0.143, 0.000, 0.500, 0.735, 1.000, 1.000, 0.700, 0.625, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 48%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 74% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 3 of 4 | 70% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, classNames, styles, header, children, highlightProps, config, actions, onRenderTypeChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Markup written around the framework | Security | 0% | The component writes content through its framework, never straight into the render tree. | Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 44 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, style, classNames, styles, header, children, highlightProps, config, actions, onRenderTypeChange. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 1% | The component delivers 10.7 MB of code from outside its repository, most of it from mermaid, highlight.js, @mermaid-js/parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Bundle size | Performance | 41% | Raw bundle is 66704 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/mermaid/Mermaid.js:81` | `unicorn/no-useless-fallback-in-spread` | error | Empty fallbacks in spreads are unnecessary |
| `es/mermaid/Mermaid.js:223` | `no-unused-expressions` | error | Expected expression to be used |
| `es/mermaid/Mermaid.js:224` | `no-unused-expressions` | error | Expected expression to be used |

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
div  text from i18n
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Mermaid
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Mermaid: [0.93, 0.50] radius: 8, color: #1a7f37
    InternalPanel: [0.82, 0.88]
    PanelContent: [0.58, 0.50]
    GroupHeaderWithRef: [0.34, 0.55]
    TabsIndicator: [0.20, 0.76]
    RawListWithRef: [0.19, 0.58]
    Panel: [0.17, 0.56]
    Flex: [0.09, 0.90]
    Collapse: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.24 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.26 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.27 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.27 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.27 | 1 | [Panel](../xyflow-xyflow/xyflow-react-panel.md) |
| 0.27 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.27 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.28 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.28 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.28 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.28 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.29 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.29 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.29 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.29 | 1 | [ComputedValue](../leboncoin-spark-web/spark-computedvalue.md) |
| 0.29 | 1 | [BackdropStack](../leboncoin-spark-android/spark-catalog-backdropstack.md) |
| 0.30 | 1 | [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) |
| 0.30 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.30 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.30 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.30 | 1 | [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) |
| 0.30 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.30 | 1 | [RelativeLineHeight](../leboncoin-spark-web/spark-relativelineheight.md) |
| 0.30 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.30 | 1 | [FadeInFadeOutWithScale](../leboncoin-spark-android/spark-fadeinfadeoutwithscale.md) |
| 0.31 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.31 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.31 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.31 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.31 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.31 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.31 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.31 | 1 | [SilentUploader](ant-design-x-silentuploader.md) |
| 0.31 | 1 | [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) |
| 0.32 | 1 | [Circle](../ant-design-ant-design/antd-circle.md) |
| 0.32 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.32 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/mermaid/Mermaid.js`
- Read on 2026-12-02
- Fingerprint `9f77c0712afd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
