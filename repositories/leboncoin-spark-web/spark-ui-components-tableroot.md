---
component: leboncoin/spark-web#packages/components/src/table/internal/TableRoot.tsx:TableRoot
name: TableRoot
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 59.51
dimensions:
  accessibility: 1
  api-design: 0.4
  code-quality: 0.9684
  composition: 1
  dependencies: 0.6354
  documentation: 0.1429
  i18n: 0.5334
  performance: 0.0606
  resilience: 0.3333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - peer-dependency-correctness
  - pluralization
  - required-input-defaults
  - small-bundle
  - small-compressed-bundle
  - small-dependency-tree
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - rhodist-pilot/primitives#apps/ssr-testing/app/primitive-merge/page.tsx:Page
  - mui/base-ui#toast/viewport/ToastViewport.mjs:ToastViewport
  - NG-ZORRO/ng-zorro-antd#components/table/src/table/tbody.component.ts:NzTbody
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-panel/tab-panel.ts:WaTabPanel
  - leboncoin/spark-web#packages/components/src/input/InputIcon.tsx:InputIcon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1ccc9b728a8d
---

# TableRoot

[← all components](../../README.md) · 59.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TableRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TableRoot"]{1.000, 1.000, 0.400, 0.143, 0.000, 0.061, 0.968, 0.635, 0.533, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 3 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 4 · 1 could not be checked | 6%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 53% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, children, stickyHeader. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'children', 'stickyHeader', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 388782 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 51102 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: className, children, stickyHeader. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/table/internal/TableRoot.tsx:110` | `jsx-a11y/no-interactive-element-to-noninteractive-role` | error | Interactive elements should not be assigned non-interactive roles. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 5 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TableKeyboardModeContext
└─ table
   ├─ thead                      text from i18n
   │  └─ TableHeaderRowRenderer  for each item
   └─ tbody                      text from computed
      ├─ tr                      when showBodySpacer is true  ·  aria-hidden="true"  ·  role="presentation"
      │  └─ td                   role="presentation"
      ├─ tr                      when bodyRows is empty and emptyStateRenderer is true
      │  └─ td                   text from i18n
      └─ TableBodyRowRenderer    for each item
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [TableBodyRowRenderer](spark-ui-components-tablebodyrowrenderer.md) | `./TableBodyRowRenderer` | 48.3 |
| [TableHeaderRowRenderer](spark-ui-components-tableheaderrowrenderer.md) | `./TableHeaderRowRenderer` | 50.6 |
| TableKeyboardModeContext | `./TableKeyboardModeContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TableRoot
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TableRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    Page · repo/ssr-testing: [0.82, 0.48]
    ToastViewport: [0.78, 0.57]
    NzTbody: [0.66, 0.66]
    WaTabPanel: [0.37, 0.90]
    InputIcon: [0.28, 0.78]
    CircularMeter.Value +1 tied: [0.24, 0.73]
    TableHeaderRowRenderer: [0.12, 0.35]
    ResponseBodyLine: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.42 | 1 | [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) |
| 0.42 | 1 | [NzTbody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztbody.md) |
| 0.43 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.43 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.43 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.43 | 1 | [TableHeaderRowRenderer](spark-ui-components-tableheaderrowrenderer.md) |
| 0.43 | 1 | [ResponseBodyLine](../react-component-table/rc-component-table-responsebodyline.md) |
| 0.43 | 1 | [RootLayout](../tailwindlabs-headlessui/playground-react-rootlayout.md) |
| 0.43 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.43 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.43 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.44 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.44 | 1 | [Skeleton.Image](../ant-design-ant-design/antd-skeleton-image.md) |
| 0.44 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.44 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.44 | 1 | [Label.RequiredIndicator](spark-ui-components-label-requiredindicator.md) |
| 0.44 | 1 | [DateRangePickerDemo](../huntabyte-bits-ui/docs-daterangepickerdemo.md) |
| 0.44 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.44 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.44 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.44 | 1 | [CircularMeter.Track](spark-ui-components-circularmeter-track.md) |
| 0.44 | 1 | [LinearCommand](../huntabyte-bits-ui/docs-linearcommand.md) |
| 0.44 | 1 | [Header](../tusen-ai-naive-ui/naive-ui-header.md) |
| 0.44 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.44 | 2 | [DateRangeFieldDemo](../huntabyte-bits-ui/docs-daterangefielddemo.md), [TimeRangeFieldDemo](../huntabyte-bits-ui/docs-timerangefielddemo.md) |
| 0.44 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.44 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.45 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.45 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) |
| 0.45 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.45 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/table/internal/TableRoot.tsx`
- Read on 2026-12-02
- Fingerprint `1ccc9b728a8d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
