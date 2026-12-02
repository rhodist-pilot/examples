---
component: leboncoin/spark-web#packages/components/src/button/Button.tsx:Button
name: Button
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 86.19
dimensions:
  accessibility: 1
  api-design: 0.9206
  code-quality: 0.887
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.7847
  i18n: 1
  performance: 0.5983
  resilience: 0.7778
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/radio-group/RadioIndicator.tsx:RadioIndicator
  - leboncoin/spark-web#packages/components/src/breadcrumb/BreadcrumbLink.tsx:Breadcrumb.Link
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxDisclosure.tsx:Combobox.Disclosure
  - leboncoin/spark-web#packages/components/src/tabs/TabsContent.tsx:Tabs.Content
  - leboncoin/spark-web#packages/components/src/radio-group/RadioInput.tsx:RadioInput
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c614788d9b3c
---

# Button

[← all components](../../README.md) · 86.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Button"]{1.000, 1.000, 0.921, 0.785, 0.740, 0.598, 0.887, 0.635, 1.000, 0.778, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 92% |
| Documentation | 0.10 | 70% | 6 of 7 | 78% |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 60%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 89% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 78% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input defaults | API Design | 44% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Component  text from i18n  ·  aria-disabled="(dynamic)"  ·  aria-busy="(dynamic)"  ·  aria-live="(dynamic)"
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [IconButton](spark-ui-components-iconbutton.md) | 72.2 |
| [Pagination.Item](spark-ui-components-pagination-item.md) | 75.1 |
| [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) | 75.3 |
| [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md) | 76.8 |
| [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md) | 76.8 |
| [Tabs.List](spark-ui-components-tabs-list.md) | 82.7 |

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · spark-ui/components: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioIndicator: [0.82, 0.38]
    Breadcrumb.Link: [0.78, 0.36]
    Combobox.Disclosure: [0.62, 0.35]
    Tabs.Content: [0.41, 0.45]
    RadioInput: [0.40, 0.38]
    Accordion.Item +12 tied: [0.31, 0.44]
    Button · bits-ui: [0.19, 0.10]
    ToggleGroup.Toggle: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [RadioIndicator](spark-ui-components-radioindicator.md) |
| 0.28 | 1 | [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) |
| 0.28 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.29 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.29 | 1 | [RadioInput](spark-ui-components-radioinput.md) |
| 0.30 | 13 | [Accordion.Item](spark-ui-components-accordion-item.md), [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md), [Dialog.Close](spark-ui-components-dialog-close.md) and 7 more |
| 0.30 | 1 | [Button · bits-ui](../huntabyte-bits-ui/bits-ui-button.md) |
| 0.31 | 1 | [ToggleGroup.Toggle](spark-ui-components-togglegroup-toggle.md) |
| 0.31 | 1 | [Close](../tusen-ai-naive-ui/naive-ui-close.md) |
| 0.31 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.31 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.31 | 1 | [FormField](spark-ui-components-formfield.md) |
| 0.32 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.32 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.32 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.32 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.33 | 2 | [RadioLabel](spark-ui-components-radiolabel.md), [SwitchLabel](spark-ui-components-switchlabel.md) |
| 0.33 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.33 | 1 | [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) |
| 0.33 | 1 | [IconButton](spark-ui-components-iconbutton.md) |
| 0.34 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.34 | 4 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/button/Button.tsx`
- Read on 2026-12-02
- Fingerprint `c614788d9b3c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
