---
component: leboncoin/spark-web#packages/components/src/file-upload/FileUploadRejectedFile.tsx:FileUpload.RejectedFile
name: FileUpload.RejectedFile
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 80.04
dimensions:
  accessibility: 1
  api-design: 0.8333
  code-quality: 0.9474
  composition: 1
  dependencies: 0.6354
  documentation: 0.7125
  i18n: 0.8
  performance: 0.319
  resilience: 0
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - pluralization
  - small-bundle
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadAcceptedFile.tsx:FileUpload.AcceptedFile
  - leboncoin/spark-web#packages/components/src/select/SelectTrigger.tsx:Select.Trigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationFirstPageTrigger.tsx:Pagination.FirstPageTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationLastPageTrigger.tsx:Pagination.LastPageTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationNextTrigger.tsx:Pagination.NextTrigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 74d17e6b909d
---

# FileUpload.RejectedFile

[← all components](../../README.md) · 80.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FileUpload.RejectedFile
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FileUpload.RejectedFile"]{1.000, 1.000, 0.833, 0.713, 0.780, 0.319, 0.947, 0.635, 0.800, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 71% |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 32%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 61462 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input documentation | Documentation | 60% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 5 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
li
├─ div
│  └─ Icon
│     └─ WarningOutline
├─ div
│  └─ div
│     ├─ div
│     │  ├─ p                 text from prop
│     │  └─ p                 text from i18n
│     └─ div                  text from i18n
│        └─ div               text from i18n  ·  for each item
└─ RejectedFileDeleteTrigger  aria-label="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |
| RejectedFileDeleteTrigger | `./FileUploadRejectedFileDeleteTrigger` | _not audited_ |
| [WarningOutline](spark-ui-icons-warningoutline.md) | `@spark-ui/icons/WarningOutline` | 61.9 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title FileUpload.RejectedFile
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUpload.RejectedFile: [0.93, 0.50] radius: 8, color: #1a7f37
    FileUpload.AcceptedFile: [0.82, 0.48]
    Select.Trigger: [0.26, 0.43]
    Pagination.FirstPageTrigger +3 tied: [0.20, 0.47]
    Combobox.Group +2 tied: [0.15, 0.43]
    Combobox.ItemText: [0.11, 0.42]
    Looper: [0.09, 0.10]
    Dropdown.Trigger: [0.08, 0.53]
    FileUpload.Trigger: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md) |
| 0.34 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.35 | 4 | [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md), [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md), [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md), [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) |
| 0.36 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.37 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.37 | 1 | [Looper](../ant-design-ant-design/antd-looper.md) |
| 0.37 | 1 | [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) |
| 0.37 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.37 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.38 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.38 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.38 | 1 | [Menu.LinkItem](spark-ui-components-menu-linkitem.md) |
| 0.38 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.38 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.38 | 1 | [Breadcrumb.Item](spark-ui-components-breadcrumb-item.md) |
| 0.39 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.39 | 1 | [Combobox.Trigger](spark-ui-components-combobox-trigger.md) |
| 0.39 | 1 | [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) |
| 0.39 | 1 | [Listbox](../tailwindlabs-headlessui/playground-vue-listbox.md) |
| 0.39 | 1 | [A11yReport](spark-a11yreport.md) |
| 0.39 | 1 | [FileUpload.PreviewImage](spark-ui-components-fileupload-previewimage.md) |
| 0.39 | 1 | [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) |
| 0.39 | 1 | [ProgressTracker.Step](spark-ui-components-progresstracker-step.md) |
| 0.39 | 1 | [TextColorPreview](spark-textcolorpreview.md) |
| 0.40 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.40 | 1 | [ConfirmContent](../ant-design-ant-design/antd-confirmcontent.md) |
| 0.40 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.40 | 1 | [FormField.CharactersCount](spark-ui-components-formfield-characterscount.md) |
| 0.40 | 1 | [Side](../ng-zorro-ng-zorro-antd/ng-zorro-antd-side.md) |
| 0.40 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.40 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.40 | 1 | [OutlineColorPreview](spark-outlinecolorpreview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/file-upload/FileUploadRejectedFile.tsx`
- Read on 2026-12-02
- Fingerprint `74d17e6b909d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
