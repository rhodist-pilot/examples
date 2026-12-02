---
component: leboncoin/spark-web#packages/components/src/file-upload/FileUploadAcceptedFile.tsx:FileUpload.AcceptedFile
name: FileUpload.AcceptedFile
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 79.14
dimensions:
  accessibility: 1
  api-design: 0.8333
  code-quality: 0.9626
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.7292
  i18n: 0.75
  performance: 0.2758
  resilience: 0
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-bundle
  - small-compressed-bundle
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadRejectedFile.tsx:FileUpload.RejectedFile
  - leboncoin/spark-web#packages/components/src/pagination/PaginationFirstPageTrigger.tsx:Pagination.FirstPageTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationLastPageTrigger.tsx:Pagination.LastPageTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationNextTrigger.tsx:Pagination.NextTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationPrevTrigger.tsx:Pagination.PrevTrigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a50de92323c4
---

# FileUpload.AcceptedFile

[← all components](../../README.md) · 79.1 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FileUpload.AcceptedFile
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FileUpload.AcceptedFile"]{1.000, 1.000, 0.833, 0.729, 0.780, 0.276, 0.963, 0.635, 0.750, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 73% |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 0 of 4 · 1 could not be checked | 28%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 96% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 75% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 68552 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Compressed bundle size | Performance | 59% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 9301 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Input documentation | Documentation | 67% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/file-upload/FileUploadAcceptedFile.tsx:46` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
li
├─ div
│  └─ Icon            text from i18n
├─ div                text from computed
│  ├─ p               text from prop
│  ├─ p               text from i18n
│  └─ div             when showProgress is true and uploadProgress is provided
│     └─ Progress     aria-label="(dynamic)"
└─ ItemDeleteTrigger  aria-label="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |
| ItemDeleteTrigger | `./FileUploadItemDeleteTrigger` | _not audited_ |
| [Progress](spark-ui-components-progress.md) | `../progress` | 80.0 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title FileUpload.AcceptedFile
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUpload.AcceptedFile: [0.93, 0.50] radius: 8, color: #1a7f37
    FileUpload.RejectedFile: [0.82, 0.57]
    Pagination.FirstPageTrigger +3 tied: [0.45, 0.49]
    FormField.CharactersCount: [0.17, 0.70]
    Breadcrumb.Item: [0.17, 0.33]
    Menu.LinkItem: [0.15, 0.90]
    Select.Trigger: [0.14, 0.38]
    SegmentedGauge.Label: [0.14, 0.66]
    Pagination.Ellipsis: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [FileUpload.RejectedFile](spark-ui-components-fileupload-rejectedfile.md) |
| 0.29 | 4 | [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md), [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md), [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md), [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) |
| 0.32 | 1 | [FormField.CharactersCount](spark-ui-components-formfield-characterscount.md) |
| 0.32 | 1 | [Breadcrumb.Item](spark-ui-components-breadcrumb-item.md) |
| 0.32 | 1 | [Menu.LinkItem](spark-ui-components-menu-linkitem.md) |
| 0.32 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.32 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.33 | 1 | [Pagination.Ellipsis](spark-ui-components-pagination-ellipsis.md) |
| 0.34 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.34 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.34 | 1 | [PriceTag](../acme-storefront/fixture-installed-storefront-pricetag.md) |
| 0.34 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.34 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.35 | 1 | [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) |
| 0.35 | 1 | [ConfirmContent](../ant-design-ant-design/antd-confirmcontent.md) |
| 0.35 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.35 | 1 | [BreadcrumbItem](../tusen-ai-naive-ui/naive-ui-breadcrumbitem.md) |
| 0.35 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.35 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.35 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.35 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.35 | 1 | [Pagination.Item](spark-ui-components-pagination-item.md) |
| 0.36 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.36 | 1 | [ListItem](../tusen-ai-naive-ui/naive-ui-listitem.md) |
| 0.36 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.36 | 2 | [Chip.Content](spark-ui-components-chip-content.md), [ChipIcon](spark-ui-components-chipicon.md) |
| 0.36 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.36 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.36 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.36 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.36 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.36 | 1 | [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/file-upload/FileUploadAcceptedFile.tsx`
- Read on 2026-12-02
- Fingerprint `a50de92323c4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
