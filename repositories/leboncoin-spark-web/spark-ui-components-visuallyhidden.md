---
component: leboncoin/spark-web#packages/components/src/visually-hidden/VisuallyHidden.tsx:VisuallyHidden
name: VisuallyHidden
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 64.73
dimensions:
  accessibility: null
  api-design: 0.9167
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: null
  performance: 0.697
  resilience: 0.5
  security: 1
  testing: 0.7
  token-compliance: 0.2044
  versioning: 1
findings: 15
failing:
  - border-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - peer-dependency-correctness
  - small-dependency-tree
  - spacing-tokens
  - theme-compatibility
  - tree-shakability
  - usage-examples
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/accordion/AccordionItem.tsx:Accordion.Item
  - leboncoin/spark-web#packages/components/src/accordion/AccordionItemContent.tsx:Accordion.ItemContent
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogAction.tsx:AlertDialog.Action
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogCancel.tsx:AlertDialog.Cancel
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogTrigger.tsx:AlertDialog.Trigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6d7c59817fd4
---

# VisuallyHidden

[← all components](../../README.md) · 64.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title VisuallyHidden
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["VisuallyHidden"]{0.204, 0.917, 0.563, 0.700, 0.697, 0.947, 0.635, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 20%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 4 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Component  7 styles, 6 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Component** — 6 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Spinner](spark-ui-components-spinner.md) | 71.3 |
| [Icon](spark-ui-components-icon.md) | 79.0 |
| [Combobox.Input](spark-ui-components-combobox-input.md) | 79.9 |
| [Skeleton](spark-ui-components-skeleton.md) | 80.0 |
| [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) | 81.2 |

## How it compares

```mermaid
quadrantChart
    title VisuallyHidden
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    VisuallyHidden: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion.Item +12 tied: [0.82, 0.85]
    Menu.CheckboxItem +1 tied: [0.45, 0.90]
    RadioIndicator: [0.42, 0.78]
    Accordion.ItemTrigger: [0.14, 0.83]
    AlertDialog.Overlay +14 tied: [0.13, 0.73]
    ButtonNestedSlottable · repo/ssr-testing +1 tied: [0.12, 0.18]
    InputAddon: [0.10, 0.77]
    Breadcrumb.Link: [0.08, 0.76]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 13 | [Accordion.Item](spark-ui-components-accordion-item.md), [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md), [Dialog.Close](spark-ui-components-dialog-close.md) and 7 more |
| 0.22 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.22 | 1 | [RadioIndicator](spark-ui-components-radioindicator.md) |
| 0.24 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.24 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.24 | 2 | [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md), [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) |
| 0.24 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.24 | 1 | [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) |
| 0.25 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.25 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.25 | 1 | [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-button.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/visually-hidden/VisuallyHidden.tsx`
- Read on 2026-12-02
- Fingerprint `6d7c59817fd4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
