---
component: huntabyte/bits-ui#docs/src/lib/components/demos/dialog-demo-nested.svelte:DialogDemoNested
name: DialogDemoNested
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.66
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9851
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - import-hygiene
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - sveltejs/kit#tests/src/tests/dialog/dialog-tooltip-test.svelte:DialogTooltipTest
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/data-attrs/data-attrs-value-content-mobile.svelte:DataAttrsValueContentMobile
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-tether.svelte:TooltipDemoTether
  - huntabyte/bits-ui#docs/src/lib/components/demos/toolbar-demo.svelte:ToolbarDemo
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/css-vars/css-vars-details-mobile.svelte:CssVarsDetailsMobile
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f57a149613a0
---

# DialogDemoNested

[← all components](../../README.md) · 57.7 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DialogDemoNested
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["DialogDemoNested"]{1.000, 0.500, 0.000, 0.000, 0.985, 0.938, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 99% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 8 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

19 elements, nested 7 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Dialog.Root
├─ Dialog.Trigger                     "Open First Dialog"
└─ Dialog.Portal
   ├─ Dialog.Overlay
   └─ Dialog.Content
      ├─ Dialog.Title                 "First Dialog"
      ├─ Dialog.Description           "This is the first dialog in the nested dialog s…"
      ├─ Dialog.Root
      │  ├─ Dialog.Trigger            "Open Second Dialog"
      │  └─ Dialog.Portal
      │     ├─ Dialog.Overlay
      │     └─ Dialog.Content
      │        ├─ Dialog.Title        "Second Dialog"
      │        ├─ Dialog.Description  "This is the second dialog in the nested dialog…"
      │        └─ Dialog.Close        "Close Second Dialog"
      └─ Dialog.Close
         └─ div
            ├─ X
            └─ span                   name "Close"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Dialog.Trigger** — Text written directly into the component, not through translation.
- (i) **Dialog.Title** — Text written directly into the component, not through translation.
- (i) **Dialog.Description** — Text written directly into the component, not through translation.
- (i) **Dialog.Trigger** — Text written directly into the component, not through translation.
- (i) **Dialog.Title** — Text written directly into the component, not through translation.
- (i) **Dialog.Description** — Text written directly into the component, not through translation.
- (i) **Dialog.Close** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Dialog.Close](../leboncoin-spark-web/spark-ui-components-dialog-close.md) | `bits-ui` | 82.4 |
| [Dialog.Content](../leboncoin-spark-web/spark-ui-components-dialog-content.md) | `bits-ui` | 83.2 |
| [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md) | `bits-ui` | 74.3 |
| [Dialog.Overlay](../leboncoin-spark-web/spark-ui-components-dialog-overlay.md) | `bits-ui` | 75.6 |
| [Dialog.Portal](../leboncoin-spark-web/spark-ui-components-dialog-portal.md) | `bits-ui` | 68.6 |
| Dialog.Root | `bits-ui` | _not audited_ |
| [Dialog.Title](../leboncoin-spark-web/spark-ui-components-dialog-title.md) | `bits-ui` | 75.6 |
| [Dialog.Trigger](../leboncoin-spark-web/spark-ui-components-dialog-trigger.md) | `bits-ui` | 82.4 |
| [X](../haruaki07-phosphor-svelte/x/phosphor-svelte-x.md) | `phosphor-svelte/lib/X` | 58.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title DialogDemoNested
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DialogDemoNested: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogTooltipTest: [0.82, 0.90]
    DataAttrsValueContentMobile: [0.62, 0.57]
    TooltipDemoTether: [0.39, 0.52]
    ToolbarDemo: [0.31, 0.48]
    CssVarsDetailsMobile: [0.25, 0.72]
    PopoverDemoHover: [0.13, 0.65]
    PropsTypeContentMobile: [0.08, 0.46]
    Toc: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.08 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.11 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.12 | 1 | [ToolbarDemo](docs-toolbardemo.md) |
| 0.12 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.14 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.14 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.14 | 1 | [Toc](docs-toc.md) |
| 0.14 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.15 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.16 | 1 | [DialogDemo](docs-dialogdemo.md) |
| 0.16 | 2 | [MeterDemoCustom](docs-meterdemocustom.md), [ProgressDemoCustom](docs-progressdemocustom.md) |
| 0.16 | 1 | [MenubarMenuTest](../sveltejs-kit/tests-menubarmenutest.md) |
| 0.16 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.16 | 1 | [AccordionDemoCustomItem](docs-accordiondemocustomitem.md) |
| 0.16 | 2 | [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md), [LinkPreviewDemo](docs-linkpreviewdemo.md) |
| 0.17 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.17 | 1 | [PropsTable](docs-propstable.md) |
| 0.17 | 2 | [DataAttrsValueContent](docs-dataattrsvaluecontent.md), [PropsTypeContent](docs-propstypecontent.md) |
| 0.18 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.18 | 1 | [AccordionNestedTest](../sveltejs-kit/tests-accordionnestedtest.md) |
| 0.19 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.19 | 1 | [DropdownMenuDemoNested](docs-dropdownmenudemonested.md) |
| 0.19 | 1 | [ContextMenuDemo](docs-contextmenudemo.md) |
| 0.19 | 1 | [DropdownMenuDemo](docs-dropdownmenudemo.md) |
| 0.19 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.19 | 1 | [TooltipDemoGroup](docs-tooltipdemogroup.md) |
| 0.19 | 1 | [TabsNestedTest](../sveltejs-kit/tests-tabsnestedtest.md) |
| 0.19 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.19 | 1 | [MeterDemo](docs-meterdemo.md) |
| 0.19 | 1 | [ContextMenuNestedSubmenuTest](../sveltejs-kit/tests-contextmenunestedsubmenutest.md) |
| 0.19 | 1 | [ContextMenuTooltipTest](../sveltejs-kit/tests-contextmenutooltiptest.md) |
| 0.19 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/dialog-demo-nested.svelte`
- Read on 2026-12-02
- Fingerprint `f57a149613a0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
