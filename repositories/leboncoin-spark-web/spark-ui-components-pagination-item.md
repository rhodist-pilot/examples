---
component: leboncoin/spark-web#packages/components/src/pagination/PaginationItem.tsx:Pagination.Item
name: Pagination.Item
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 75.1
dimensions:
  accessibility: 0.8461
  api-design: 0.7143
  code-quality: 1
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.75
  i18n: 0
  performance: 0.697
  resilience: 0
  security: 0.8696
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - translatable-text
  - tree-shakability
  - validated-urls
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/pagination/PaginationFirstPageTrigger.tsx:Pagination.FirstPageTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationLastPageTrigger.tsx:Pagination.LastPageTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationNextTrigger.tsx:Pagination.NextTrigger
  - leboncoin/spark-web#packages/components/src/pagination/PaginationPrevTrigger.tsx:Pagination.PrevTrigger
  - leboncoin/spark-web#packages/components/src/breadcrumb/BreadcrumbItem.tsx:Breadcrumb.Item
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 2f5acbbd1e2f
---

# Pagination.Item

[← all components](../../README.md) · 75.1 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Pagination.Item
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Pagination.Item"]{0.846, 1.000, 0.714, 0.750, 0.800, 0.697, 1.000, 0.635, 0.000, 0.000, 0.750, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 85% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 71% |
| Documentation | 0.10 | 70% | 6 of 7 | 75% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, value, ref. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Keyboard operability | Accessibility | 33% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 3 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
li         text from computed
├─ Button  when href is true
│  └─ a    text from computed
└─ Button  text from computed  ·  when href is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](spark-ui-components-button.md) | `../button` | 86.2 |

## How it compares

```mermaid
quadrantChart
    title Pagination.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Pagination.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    Pagination.FirstPageTrigger +3 tied: [0.82, 0.66]
    Breadcrumb.Item: [0.20, 0.57]
    Menu.LinkItem: [0.12, 0.90]
    FileUpload.AcceptedFile: [0.12, 0.67]
    Combobox.ClearButton: [0.11, 0.68]
    ProgressTracker.Step: [0.10, 0.73]
    InputGroup.ClearButton: [0.10, 0.85]
    IconButton: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 4 | [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md), [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md), [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md), [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) |
| 0.33 | 1 | [Breadcrumb.Item](spark-ui-components-breadcrumb-item.md) |
| 0.35 | 1 | [Menu.LinkItem](spark-ui-components-menu-linkitem.md) |
| 0.35 | 1 | [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md) |
| 0.36 | 1 | [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) |
| 0.36 | 1 | [ProgressTracker.Step](spark-ui-components-progresstracker-step.md) |
| 0.36 | 1 | [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) |
| 0.36 | 1 | [IconButton](spark-ui-components-iconbutton.md) |
| 0.36 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.37 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.37 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.37 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.37 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.37 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.37 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.37 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.38 | 1 | [Textarea](spark-ui-components-textarea.md) |
| 0.38 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.38 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.38 | 1 | [Combobox.Trigger](spark-ui-components-combobox-trigger.md) |
| 0.38 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/pagination/PaginationItem.tsx`
- Read on 2026-12-02
- Fingerprint `2f5acbbd1e2f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
