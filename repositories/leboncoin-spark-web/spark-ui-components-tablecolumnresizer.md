---
component: leboncoin/spark-web#packages/components/src/table/internal/TableColumnResizer.tsx:TableColumnResizer
name: TableColumnResizer
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 55.81
dimensions:
  accessibility: 0.9318
  api-design: 0.25
  code-quality: 1
  composition: 0.3
  dependencies: 0.6354
  documentation: 0.1429
  i18n: null
  performance: 0.2943
  resilience: 0.25
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - form-integration
  - input-documentation
  - light-dependencies
  - peer-dependency-correctness
  - required-input-defaults
  - semantic-elements
  - small-bundle
  - small-dependency-tree
  - state-coverage
  - style-overrides
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - mui/base-ui#utils/InternalBackdrop.mjs:InternalBackdrop
  - sveltejs/kit#tests/src/tests/label/label-test.svelte:LabelTest
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/ComponentItem.kt:ComponentItemWidthPreview
  - ant-design/ant-design#components/table/hooks/useFilter/FilterWrapper.tsx:FilterDropdownMenuWrapper
  - sveltejs/kit#tests/src/tests/collapsible/collapsible-replacement-test.svelte:CollapsibleReplacementTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1f5a059773da
---

# TableColumnResizer

[← all components](../../README.md) · 55.8 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TableColumnResizer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TableColumnResizer"]{0.932, 1.000, 0.250, 0.143, 0.000, 0.294, 1.000, 0.635, 0.250, 0.300, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 93% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 25%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 5 | 29%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: column, ariaLabel, resizeState, resizeCallbacks. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 132520 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: column, ariaLabel, resizeState, resizeCallbacks. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Missing required inputs | Resilience & Error Handling | 25% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'column', 'resizeState', 'resizeCallbacks', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Dependency weight | Performance | 30% | The component delivers little code from outside its own repository. | The component delivers 228.4 KB of code from outside its repository, most of it from react-aria, @internationalized/string, class-variance-authority. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div       role="presentation"
└─ input
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TableColumnHeader](spark-ui-components-tablecolumnheader.md) | 56.7 |

## How it compares

```mermaid
quadrantChart
    title TableColumnResizer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TableColumnResizer: [0.93, 0.50] radius: 8, color: #1a7f37
    InternalBackdrop: [0.82, 0.77]
    LabelTest: [0.58, 0.73]
    ComponentItemWidthPreview: [0.45, 0.85]
    FilterDropdownMenuWrapper: [0.20, 0.75]
    CollapsibleReplacementTest: [0.14, 0.84]
    FileUploadPreviewPDFViewer +2 tied: [0.12, 0.90]
    AspectRatioDemo: [0.12, 0.74]
    AccordionDemoMultiple +2 tied: [0.08, 0.79]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [InternalBackdrop](../mui-base-ui/base-ui-react-internalbackdrop.md) |
| 0.29 | 1 | [LabelTest](../sveltejs-kit/tests-labeltest.md) |
| 0.29 | 1 | [ComponentItemWidthPreview](../leboncoin-spark-android/spark-catalog-componentitemwidthpreview.md) |
| 0.30 | 1 | [FilterDropdownMenuWrapper](../ant-design-ant-design/antd-filterdropdownmenuwrapper.md) |
| 0.31 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.31 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.31 | 1 | [AspectRatioDemo](../huntabyte-bits-ui/docs-aspectratiodemo.md) |
| 0.31 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.31 | 1 | [DropdownMenuDemoTransition](../huntabyte-bits-ui/docs-dropdownmenudemotransition.md) |
| 0.31 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.31 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.31 | 1 | [ToggleGroupDemo](../huntabyte-bits-ui/docs-togglegroupdemo.md) |
| 0.31 | 2 | [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.31 | 1 | [Element](../tusen-ai-naive-ui/naive-ui-element.md) |
| 0.31 | 1 | [Home](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-multiple-elements-home.md) |
| 0.31 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.31 | 1 | [TooltipDemoTransition](../huntabyte-bits-ui/docs-tooltipdemotransition.md) |
| 0.32 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.32 | 1 | [SelectDemoCustomAnchor](../huntabyte-bits-ui/docs-selectdemocustomanchor.md) |
| 0.32 | 1 | [AvatarDemo](../huntabyte-bits-ui/docs-avatardemo.md) |
| 0.32 | 1 | [HomeToolbar](../huntabyte-bits-ui/docs-hometoolbar.md) |
| 0.32 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.32 | 1 | [ComboboxInput](../huntabyte-bits-ui/bits-ui-comboboxinput.md) |
| 0.32 | 1 | [LightSwitch](../huntabyte-bits-ui/docs-lightswitch.md) |
| 0.32 | 1 | [DropdownMenuInitiallyOpenTest](../sveltejs-kit/tests-dropdownmenuinitiallyopentest.md) |
| 0.32 | 1 | [Flex](../tusen-ai-naive-ui/naive-ui-flex.md) |
| 0.32 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.32 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.32 | 2 | [ContextMenuDemoTransition](../huntabyte-bits-ui/docs-contextmenudemotransition.md), [TooltipDemo](../huntabyte-bits-ui/docs-tooltipdemo.md) |
| 0.32 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.32 | 1 | [DraggableCore](../react-grid-layout-react-draggable/react-draggable-draggablecore.md) |
| 0.32 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/table/internal/TableColumnResizer.tsx`
- Read on 2026-12-02
- Fingerprint `1f5a059773da`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
