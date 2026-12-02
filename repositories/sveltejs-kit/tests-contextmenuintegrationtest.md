---
component: sveltejs/kit#tests/src/tests/context-menu/context-menu-integration-test.svelte:ContextMenuIntegrationTest
name: ContextMenuIntegrationTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 70.58
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: null
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - state-coverage
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/text-selection-layer/text-selection-layer-test.svelte:TextSelectionLayerTest
  - sveltejs/kit#tests/src/tests/dialog/dialog-integration-test.svelte:DialogIntegrationTest
  - sveltejs/kit#tests/src/tests/dialog/dialog-alert-dialog-nested-test.svelte:DialogAlertDialogNestedTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-group.svelte:TooltipDemoGroup
  - sveltejs/kit#tests/src/tests/dialog/dialog-nested-test.svelte:DialogNestedTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3ea8dc25229a
---

# ContextMenuIntegrationTest

[← all components](../../README.md) · 70.6 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ContextMenuIntegrationTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ContextMenuIntegrationTest"]{1.000, 0.500, 0.000, 0.740, 1.000, 1.000, 1.000, 0.000, 0.625, 1.000}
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
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 12 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

39 elements, nested 7 deep: 0 interactive, 0 shown only under a condition, and 4 places where it accepts other content. Read from the source code; the component was never run.

```text
main
├─ slot                         slot: contextMenu
├─ DropdownMenu.Root
│  ├─ DropdownMenu.Trigger      "open"
│  └─ DropdownMenu.Portal
│     └─ DropdownMenu.Content
│        └─ DropdownMenu.Item   "Hello"
├─ slot                         slot: contextMenu
├─ Dialog.Root
│  ├─ Dialog.Trigger            "open"
│  └─ Dialog.Portal
│     └─ Dialog.Content
│        ├─ slot                slot: contextMenu
│        └─ Dialog.Close        "close"
├─ Popover.Root
│  ├─ Popover.Trigger           "open"
│  └─ Popover.Portal
│     └─ Popover.Content
│        └─ slot                slot: contextMenu
└─ ContextMenu.Root
   ├─ ContextMenu.Trigger
   │  ├─ Popover.Root
   │  │  ├─ Popover.Trigger     "open"
   │  │  └─ Popover.Portal
   │  │     └─ Popover.Content  "Hello"
   │  ├─ Select.Root
   │  │  ├─ Select.Trigger      "open"
   │  │  └─ Select.Portal
   │  │     └─ Select.Content
   │  │        └─ Select.Item   "Hello"
   │  └─ Select.Root
   │     ├─ Select.Trigger      "open"
   │     └─ Select.Portal
   │        └─ Select.Content
   │           └─ Select.Item   "Hello"
   └─ ContextMenu.Portal
      └─ ContextMenu.Content
         └─ ContextMenu.Item
            └─ span             name "item"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **DropdownMenu.Trigger** — Text written directly into the component, not through translation.
- (i) **DropdownMenu.Item** — Text written directly into the component, not through translation.
- (i) **Dialog.Trigger** — Text written directly into the component, not through translation.
- (i) **Dialog.Close** — Text written directly into the component, not through translation.
- (i) **Popover.Trigger** — Text written directly into the component, not through translation.
- (i) **Popover.Trigger** — Text written directly into the component, not through translation.
- (i) **Popover.Content** — Text written directly into the component, not through translation.
- (i) **Select.Trigger** — Text written directly into the component, not through translation.
- (i) **Select.Item** — Text written directly into the component, not through translation.
- (i) **Select.Trigger** — Text written directly into the component, not through translation.
- (i) **Select.Item** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ContextMenu.Content | `bits-ui` | _not audited_ |
| ContextMenu.Item | `bits-ui` | _not audited_ |
| ContextMenu.Portal | `bits-ui` | _not audited_ |
| ContextMenu.Root | `bits-ui` | _not audited_ |
| ContextMenu.Trigger | `bits-ui` | _not audited_ |
| [Dialog.Close](../leboncoin-spark-web/spark-ui-components-dialog-close.md) | `bits-ui` | 82.4 |
| [Dialog.Content](../leboncoin-spark-web/spark-ui-components-dialog-content.md) | `bits-ui` | 83.2 |
| [Dialog.Portal](../leboncoin-spark-web/spark-ui-components-dialog-portal.md) | `bits-ui` | 68.6 |
| Dialog.Root | `bits-ui` | _not audited_ |
| [Dialog.Trigger](../leboncoin-spark-web/spark-ui-components-dialog-trigger.md) | `bits-ui` | 82.4 |
| DropdownMenu.Content | `bits-ui` | _not audited_ |
| DropdownMenu.Item | `bits-ui` | _not audited_ |
| DropdownMenu.Portal | `bits-ui` | _not audited_ |
| DropdownMenu.Root | `bits-ui` | _not audited_ |
| DropdownMenu.Trigger | `bits-ui` | _not audited_ |
| [Popover.Content](../leboncoin-spark-web/spark-ui-components-popover-content.md) | `bits-ui` | 79.6 |
| [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) | `bits-ui` | 73.2 |
| Popover.Root | `bits-ui` | _not audited_ |
| [Popover.Trigger](../leboncoin-spark-web/spark-ui-components-popover-trigger.md) | `bits-ui` | 77.3 |
| Select.Content | `bits-ui` | _not audited_ |
| [Select.Item](../leboncoin-spark-web/spark-ui-components-select-item.md) | `bits-ui` | 81.3 |
| Select.Portal | `bits-ui` | _not audited_ |
| Select.Root | `bits-ui` | _not audited_ |
| [Select.Trigger](../leboncoin-spark-web/spark-ui-components-select-trigger.md) | `bits-ui` | 77.5 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ContextMenuIntegrationTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ContextMenuIntegrationTest: [0.93, 0.50] radius: 8, color: #1a7f37
    TextSelectionLayerTest: [0.82, 0.30]
    DialogIntegrationTest: [0.59, 0.49]
    DialogAlertDialogNestedTest: [0.48, 0.49]
    TooltipDemoGroup: [0.46, 0.10]
    DialogNestedTest: [0.45, 0.49]
    DialogSingleFocusableTest: [0.39, 0.49]
    PopoverScrollJitterTest: [0.21, 0.49]
    DialogScrollbarGutterTest: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [TextSelectionLayerTest](tests-textselectionlayertest.md) |
| 0.21 | 1 | [DialogIntegrationTest](tests-dialogintegrationtest.md) |
| 0.22 | 1 | [DialogAlertDialogNestedTest](tests-dialogalertdialognestedtest.md) |
| 0.22 | 1 | [TooltipDemoGroup](../huntabyte-bits-ui/docs-tooltipdemogroup.md) |
| 0.22 | 1 | [DialogNestedTest](tests-dialognestedtest.md) |
| 0.23 | 1 | [DialogSingleFocusableTest](tests-dialogsinglefocusabletest.md) |
| 0.24 | 1 | [PopoverScrollJitterTest](tests-popoverscrolljittertest.md) |
| 0.25 | 1 | [DialogScrollbarGutterTest](tests-dialogscrollbarguttertest.md) |
| 0.25 | 1 | [DialogDemoNested](../huntabyte-bits-ui/docs-dialogdemonested.md) |
| 0.25 | 1 | [TooltipTetherGapTest](tests-tooltiptethergaptest.md) |
| 0.26 | 1 | [MenubarMenuTest](tests-menubarmenutest.md) |
| 0.26 | 1 | [DialogTooltipTest](tests-dialogtooltiptest.md) |
| 0.26 | 1 | [AccordionDemoCheckoutSteps](../huntabyte-bits-ui/docs-accordiondemocheckoutsteps.md) |
| 0.27 | 1 | [DropdownMenuTooltipTriggerTest](tests-dropdownmenutooltiptriggertest.md) |
| 0.27 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.27 | 1 | [TooltipSingletonTest](tests-tooltipsingletontest.md) |
| 0.27 | 1 | [ToolbarDemo](../huntabyte-bits-ui/docs-toolbardemo.md) |
| 0.27 | 1 | [DropdownMenuDemoNested](../huntabyte-bits-ui/docs-dropdownmenudemonested.md) |
| 0.28 | 1 | [AccordionNestedTest](tests-accordionnestedtest.md) |
| 0.28 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.28 | 1 | [TooltipSafePolygonIntermediateTargetTest](tests-tooltipsafepolygonintermediatetargettest.md) |
| 0.28 | 1 | [RadioGroupPopoverTest](tests-radiogrouppopovertest.md) |
| 0.28 | 1 | [CardToggle](../huntabyte-bits-ui/docs-cardtoggle.md) |
| 0.28 | 1 | [CopyPageDropdown](../huntabyte-bits-ui/docs-copypagedropdown.md) |
| 0.29 | 1 | [TabsNestedTest](tests-tabsnestedtest.md) |
| 0.29 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.29 | 1 | [CollapsibleTest](tests-collapsibletest.md) |
| 0.29 | 1 | [ContextMenuNestedSubmenuTest](tests-contextmenunestedsubmenutest.md) |
| 0.29 | 1 | [ContextMenuDemoNested](../huntabyte-bits-ui/docs-contextmenudemonested.md) |
| 0.29 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.29 | 1 | [PropsTypeContentMobile](../huntabyte-bits-ui/docs-propstypecontentmobile.md) |
| 0.29 | 1 | [ContextMenuTooltipTest](tests-contextmenutooltiptest.md) |
| 0.29 | 1 | [CheckboxDemoGroup](../huntabyte-bits-ui/docs-checkboxdemogroup.md) |
| 0.29 | 1 | [CollapsibleForceMountTest](tests-collapsibleforcemounttest.md) |
| 0.29 | 1 | [TooltipSingletonForceMountTest](tests-tooltipsingletonforcemounttest.md) |
| 0.29 | 1 | [AlertDialogDemo](../huntabyte-bits-ui/docs-alertdialogdemo.md) |
| 0.29 | 1 | [Toc](../huntabyte-bits-ui/docs-toc.md) |
| 0.29 | 1 | [FocusScopeScrollTest](tests-focusscopescrolltest.md) |
| 0.29 | 1 | [DataAttrsTable](../huntabyte-bits-ui/docs-dataattrstable.md) |
| 0.29 | 1 | [MenubarNestedTest](tests-menubarnestedtest.md) |

## Where these numbers came from

- Source: `tests/src/tests/context-menu/context-menu-integration-test.svelte`
- Read on 2026-12-02
- Fingerprint `3ea8dc25229a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
