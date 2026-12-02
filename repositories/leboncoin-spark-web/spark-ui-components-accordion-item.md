---
component: leboncoin/spark-web#packages/components/src/accordion/AccordionItem.tsx:Accordion.Item
name: Accordion.Item
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 81.53
dimensions:
  accessibility: null
  api-design: 0.9167
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.697
  resilience: 0.5
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/accordion/AccordionItemContent.tsx:Accordion.ItemContent
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogAction.tsx:AlertDialog.Action
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogCancel.tsx:AlertDialog.Cancel
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogTrigger.tsx:AlertDialog.Trigger
  - leboncoin/spark-web#packages/components/src/dialog/DialogClose.tsx:Dialog.Close
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 24580a3d34df
---

# Accordion.Item

[← all components](../../README.md) · 81.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Accordion.Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Accordion.Item"]{1.000, 0.917, 0.563, 0.740, 0.697, 0.947, 0.635, 1.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: asChild, ref. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BaseAccordion.Item  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BaseAccordion.Item | `@base-ui/react/accordion` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) | 52.0 |
| [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) | 54.2 |
| [AccordionDemoTransitions](../huntabyte-bits-ui/docs-accordiondemotransitions.md) | 54.2 |
| [AccordionDemoCheckoutSteps](../huntabyte-bits-ui/docs-accordiondemocheckoutsteps.md) | 57.0 |
| [AccordionDemoHorizontalCards](../huntabyte-bits-ui/docs-accordiondemohorizontalcards.md) | 59.1 |
| [A11yAccordion](spark-a11yaccordion.md) | 59.3 |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accordion-page-page.md) | 62.8 |
| [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) | 63.3 |
| [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) | 65.5 |
| [AccordionSingleForceMountTest](../sveltejs-kit/tests-accordionsingleforcemounttest.md) | 67.3 |
| [AccordionMultiTest](../sveltejs-kit/tests-accordionmultitest.md) | 68.6 |
| [AccordionSingleTest](../sveltejs-kit/tests-accordionsingletest.md) | 68.6 |
| [AccordionNestedTest](../sveltejs-kit/tests-accordionnestedtest.md) | 69.6 |
| [AccordionSingleTestControlled](../sveltejs-kit/tests-accordionsingletestcontrolled.md) | 71.1 |
| [AccordionMountAnimationTest](../sveltejs-kit/tests-accordionmountanimationtest.md) | 72.0 |
| [AccordionMultiTestControlled](../sveltejs-kit/tests-accordionmultitestcontrolled.md) | 73.0 |
| [AccordionHiddenUntilFoundTest](../sveltejs-kit/tests-accordionhiddenuntilfoundtest.md) | 77.2 |
| [AccordionMultiHiddenUntilFoundTest](../sveltejs-kit/tests-accordionmultihiddenuntilfoundtest.md) | 77.2 |

## Measures the same as

Rhodist measured this component as identical to at least 6 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md) | identical |
| [AlertDialog.Action](spark-ui-components-alertdialog-action.md) | identical |
| [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md) | identical |
| [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md) | identical |
| [Dialog.Close](spark-ui-components-dialog-close.md) | identical |
| [Dialog.Trigger](spark-ui-components-dialog-trigger.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Accordion.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Accordion.Item +12 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.CheckboxItem +1 tied: [0.82, 0.71]
    RadioIndicator: [0.70, 0.35]
    Accordion.ItemTrigger: [0.37, 0.50]
    InputAddon: [0.32, 0.32]
    AlertDialog.Overlay +14 tied: [0.30, 0.20]
    Breadcrumb.Link: [0.24, 0.31]
    Tabs.Content: [0.13, 0.59]
    Badge +1 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 12 | [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md), [Dialog.Close](spark-ui-components-dialog-close.md), [Dialog.Trigger](spark-ui-components-dialog-trigger.md) and 6 more |
| 0.09 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.10 | 1 | [RadioIndicator](spark-ui-components-radioindicator.md) |
| 0.12 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.13 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.13 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.13 | 1 | [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) |
| 0.14 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.15 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.15 | 1 | [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) |
| 0.15 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.16 | 1 | [RadioInput](spark-ui-components-radioinput.md) |
| 0.17 | 1 | [Accordion.ItemHeader](spark-ui-components-accordion-itemheader.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/accordion/AccordionItem.tsx`
- Read on 2026-12-02
- Fingerprint `24580a3d34df`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
