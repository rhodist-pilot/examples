---
component: react-component/collapse#es/PanelContent.js:PanelContent
name: PanelContent
repository: react-component/collapse
origin: installed
owner: null
ownerSource: null
version: 1.3.0
score: 58.11
dimensions:
  accessibility: 0
  api-design: 0.6
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.5952
  resilience: 0.3
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - ant-design/ant-design#components/splitter/Panel.tsx:InternalPanel
  - ant-design/ant-design#components/flex/index.tsx:Flex
  - react-component/listy#es/GroupHeader.js:GroupHeaderWithRef
  - react-component/steps#es/StepIcon.js:StepIcon
  - mui/base-ui#tabs/indicator/TabsIndicator.mjs:TabsIndicator
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c60f89d42725
---

# PanelContent

[← all components](../../README.md) · 58.1 · react · react-component/collapse

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PanelContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PanelContent"]{0.000, 1.000, 0.600, 0.214, 0.000, 0.595, 1.000, 1.000, 1.000, 0.300, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 · 1 could not be checked | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 30%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, forceRender, className, style, children, isActive, id, role, classNames, styles. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, forceRender, className, style, children, isActive, id, role, classNames, styles. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 30% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'style', 'children', 'id', 'role', 'classNames', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div             role="(dynamic)"
└─ div          text from prop
   └─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title PanelContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PanelContent: [0.93, 0.50] radius: 8, color: #1a7f37
    InternalPanel: [0.82, 0.88]
    Flex: [0.47, 0.90]
    GroupHeaderWithRef: [0.43, 0.56]
    StepIcon: [0.40, 0.64]
    TabsIndicator: [0.25, 0.77]
    PtgCircle: [0.24, 0.60]
    FloatingPortalLite: [0.09, 0.61]
    Content: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.15 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.16 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.16 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.18 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.18 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.20 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.20 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.20 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.20 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.20 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.21 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.22 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.22 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.23 | 1 | [Collapse](rc-component-collapse-collapse.md) |
| 0.23 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.23 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.23 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.23 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.23 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.23 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.24 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.24 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.24 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.24 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.24 | 1 | [Placeholder](../ant-design-x/ant-design-x-placeholder.md) |
| 0.24 | 1 | [TabPane · naive-ui](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.24 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.24 | 1 | [TabPane · @rc-component/tabs](../react-component-tabs/rc-component-tabs-tabpane.md) |
| 0.25 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.25 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.25 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.25 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.25 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.25 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.25 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.26 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.26 | 1 | [Panel](../xyflow-xyflow/xyflow-react-panel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/PanelContent.js`
- Read on 2026-12-02
- Fingerprint `c60f89d42725`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
