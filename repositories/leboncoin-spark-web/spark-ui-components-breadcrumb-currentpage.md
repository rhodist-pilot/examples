---
component: leboncoin/spark-web#packages/components/src/breadcrumb/BreadcrumbCurrentPage.tsx:Breadcrumb.CurrentPage
name: Breadcrumb.CurrentPage
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.7
dimensions:
  accessibility: 0.88
  api-design: 0.8889
  code-quality: 1
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.7315
  resilience: 0.3333
  security: 1
  testing: 0.5385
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
  - interaction-tests
  - keyboard-operability
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/icon-button/IconButton.tsx:IconButton
  - huntabyte/bits-ui#docs/src/lib/components/markdown/a.svelte:A
  - huntabyte/bits-ui#docs/src/lib/components/navigation/mobile-link.svelte:MobileLink
  - leboncoin/spark-web#packages/components/src/accordion/AccordionItemTrigger.tsx:Accordion.ItemTrigger
  - leboncoin/spark-web#packages/components/src/popover/PopoverContent.tsx:Popover.Content
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 519b57c14085
---

# Breadcrumb.CurrentPage

[← all components](../../README.md) · 78.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Breadcrumb.CurrentPage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Breadcrumb.CurrentPage"]{0.880, 1.000, 0.889, 0.563, 0.538, 0.732, 1.000, 0.635, 1.000, 0.333, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 8 | 88% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 3 of 5 | 73% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: asChild, className, ref. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Component    text from prop  ·  role="link"  ·  aria-disabled="true"  ·  aria-current="page"
└─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Component** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ComponentDecisionGuide](spark-componentdecisionguide.md) | 53.3 |
| [A11yBreadcrumb](spark-a11ybreadcrumb.md) | 59.8 |

## How it compares

```mermaid
quadrantChart
    title Breadcrumb.CurrentPage
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Breadcrumb.CurrentPage: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButton: [0.82, 0.35]
    A: [0.71, 0.11]
    MobileLink: [0.68, 0.10]
    Accordion.ItemTrigger: [0.26, 0.56]
    Popover.Content: [0.18, 0.52]
    Combobox.Disclosure: [0.16, 0.47]
    Select.Items: [0.12, 0.47]
    Breadcrumb.Separator: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [IconButton](spark-ui-components-iconbutton.md) |
| 0.33 | 1 | [A](../huntabyte-bits-ui/docs-a.md) |
| 0.33 | 1 | [MobileLink](../huntabyte-bits-ui/docs-mobilelink.md) |
| 0.35 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.35 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.35 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.36 | 1 | [Select.Items](spark-ui-components-select-items.md) |
| 0.36 | 1 | [Breadcrumb.Separator](spark-ui-components-breadcrumb-separator.md) |
| 0.36 | 1 | [RadioIndicator](spark-ui-components-radioindicator.md) |
| 0.36 | 1 | [Tabs.List](spark-ui-components-tabs-list.md) |
| 0.36 | 1 | [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) |
| 0.36 | 1 | [Accordion.ItemHeader](spark-ui-components-accordion-itemheader.md) |
| 0.36 | 1 | [Button](../huntabyte-bits-ui/bits-ui-button.md) |
| 0.36 | 1 | [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) |
| 0.36 | 1 | [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) |
| 0.36 | 1 | [Chip.ClearButton](spark-ui-components-chip-clearbutton.md) |
| 0.36 | 1 | [Textarea](spark-ui-components-textarea.md) |
| 0.36 | 13 | [Accordion.Item](spark-ui-components-accordion-item.md), [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md), [Dialog.Close](spark-ui-components-dialog-close.md) and 7 more |
| 0.36 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.37 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.37 | 1 | [Card](spark-documentation-helpers-card-index-card.md) |
| 0.37 | 1 | [SegmentedGauge.Track](spark-ui-components-segmentedgauge-track.md) |
| 0.37 | 4 | [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md), [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md), [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md), [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/breadcrumb/BreadcrumbCurrentPage.tsx`
- Read on 2026-12-02
- Fingerprint `519b57c14085`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
