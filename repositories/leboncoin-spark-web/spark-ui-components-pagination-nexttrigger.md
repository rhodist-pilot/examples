---
component: leboncoin/spark-web#packages/components/src/pagination/PaginationNextTrigger.tsx:Pagination.NextTrigger
name: Pagination.NextTrigger
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.96
dimensions:
  accessibility: 1
  api-design: 0.8333
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 0.6667
  performance: 0.6956
  resilience: 0
  security: 0.8696
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - validated-urls
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/pagination/PaginationFirstPageTrigger.tsx:Pagination.FirstPageTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationLastPageTrigger.tsx:Pagination.LastPageTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationPrevTrigger.tsx:Pagination.PrevTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationItem.tsx:Pagination.Item
  - leboncoin/spark-web#packages/components/src/breadcrumb/BreadcrumbItem.tsx:Breadcrumb.Item
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6fd094307595
---

# Pagination.NextTrigger

[← all components](../../README.md) · 79.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Pagination.NextTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Pagination.NextTrigger"]{1.000, 1.000, 0.833, 0.563, 0.800, 0.696, 0.947, 0.635, 0.667, 0.000, 0.750, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, ref. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
li             text from computed
├─ IconButton  when href is true
│  └─ a        text from prop
└─ IconButton  text from prop  ·  when href is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [IconButton](spark-ui-components-iconbutton.md) | `../icon-button` | 72.2 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yPagination](spark-a11ypagination.md) | 59.3 |

## Measures the same as

Rhodist measured this component as identical to 3 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md) | identical |
| [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md) | identical |
| [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Pagination.NextTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Pagination.NextTrigger +3 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Pagination.Item: [0.82, 0.10]
    Breadcrumb.Item: [0.48, 0.28]
    Popover.CloseButton: [0.18, 0.39]
    InputAddon: [0.13, 0.44]
    AlertDialog.Overlay +14 tied: [0.10, 0.22]
    Popover.Anchor +1 tied: [0.10, 0.33]
    FileUpload.AcceptedFile: [0.09, 0.52]
    Popover.Content: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 3 | [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md), [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md), [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) |
| 0.19 | 1 | [Pagination.Item](spark-ui-components-pagination-item.md) |
| 0.23 | 1 | [Breadcrumb.Item](spark-ui-components-breadcrumb-item.md) |
| 0.27 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.28 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.29 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.29 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.29 | 1 | [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md) |
| 0.29 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.29 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.29 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.29 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.29 | 1 | [ListItem](../tusen-ai-naive-ui/naive-ui-listitem.md) |
| 0.30 | 1 | [Menu.LinkItem](spark-ui-components-menu-linkitem.md) |
| 0.30 | 1 | [TextareaGroup.ClearButton](spark-ui-components-textareagroup-clearbutton.md) |
| 0.30 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.30 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.31 | 1 | [Li](../tusen-ai-naive-ui/naive-ui-li.md) |
| 0.31 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.31 | 1 | [AlertDialog.Description](spark-ui-components-alertdialog-description.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/pagination/PaginationNextTrigger.tsx`
- Read on 2026-12-02
- Fingerprint `6fd094307595`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
