---
component: leboncoin/spark-web#packages/components/src/breadcrumb/BreadcrumbLink.tsx:Breadcrumb.Link
name: Breadcrumb.Link
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.14
dimensions:
  accessibility: null
  api-design: 0.875
  code-quality: 1
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: null
  performance: 0.7315
  resilience: 0.25
  security: 0.8696
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - validated-urls
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/radio-group/RadioIndicator.tsx:RadioIndicator
  - leboncoin/spark-web#packages/components/src/accordion/AccordionItem.tsx:Accordion.Item
  - leboncoin/spark-web#packages/components/src/accordion/AccordionItemContent.tsx:Accordion.ItemContent
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogAction.tsx:AlertDialog.Action
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogCancel.tsx:AlertDialog.Cancel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 34a395b66f56
---

# Breadcrumb.Link

[← all components](../../README.md) · 78.1 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Breadcrumb.Link
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Breadcrumb.Link"]{1.000, 0.875, 0.563, 0.700, 0.732, 1.000, 0.635, 0.250, 0.750, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 88% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 73% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: asChild, className, href, ref. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TextLink
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [TextLink](spark-ui-components-textlink.md) | `../text-link` | 85.4 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ComponentDecisionGuide](spark-componentdecisionguide.md) | 53.3 |
| [A11yBreadcrumb](spark-a11ybreadcrumb.md) | 59.8 |

## How it compares

```mermaid
quadrantChart
    title Breadcrumb.Link
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Breadcrumb.Link: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioIndicator: [0.82, 0.55]
    Accordion.Item +12 tied: [0.41, 0.76]
    Tabs.Content: [0.26, 0.79]
    Menu.CheckboxItem +1 tied: [0.23, 0.90]
    RadioInput: [0.15, 0.55]
    Accordion.ItemTrigger: [0.09, 0.69]
    AlertDialog.Overlay +14 tied: [0.08, 0.39]
    Popover.CloseButton: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.07 | 1 | [RadioIndicator](spark-ui-components-radioindicator.md) |
| 0.13 | 13 | [Accordion.Item](spark-ui-components-accordion-item.md), [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md), [Dialog.Close](spark-ui-components-dialog-close.md) and 7 more |
| 0.16 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.16 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.17 | 1 | [RadioInput](spark-ui-components-radioinput.md) |
| 0.18 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.18 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.18 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.19 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.19 | 1 | [TextareaGroup.ClearButton](spark-ui-components-textareagroup-clearbutton.md) |
| 0.19 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.20 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/breadcrumb/BreadcrumbLink.tsx`
- Read on 2026-12-02
- Fingerprint `34a395b66f56`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
