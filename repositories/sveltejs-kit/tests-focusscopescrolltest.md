---
component: sveltejs/kit#tests/src/tests/utilities/focus-scope/focus-scope-scroll-test.svelte:FocusScopeScrollTest
name: FocusScopeScrollTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 72.94
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: null
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - state-coverage
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-safe-polygon-intermediate-target-test.svelte:TooltipSafePolygonIntermediateTargetTest
  - sveltejs/kit#tests/src/tests/dropdown-menu/dropdown-menu-tooltip-trigger-test.svelte:DropdownMenuTooltipTriggerTest
  - sveltejs/kit#tests/src/tests/combobox/combobox-trigger-input-test.svelte:ComboboxTriggerInputTest
  - sveltejs/kit#tests/src/tests/select/select-child-trigger-test.svelte:SelectChildTriggerTest
  - sveltejs/kit#tests/src/tests/dialog/dialog-scrollbar-gutter-test.svelte:DialogScrollbarGutterTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 661767dd0a02
---

# FocusScopeScrollTest

[← all components](../../README.md) · 72.9 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FocusScopeScrollTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["FocusScopeScrollTest"]{1.000, 1.000, 0.500, 0.000, 0.769, 1.000, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 3 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 5 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
main
├─ button                 name "outside"
├─ Dialog.Root
│  ├─ Dialog.Trigger      "open"
│  └─ Dialog.Portal
│     └─ Dialog.Content
│        └─ Dialog.Close  "close"
└─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **button** — Text written directly into the component, not through translation.
- (i) **Dialog.Trigger** — Text written directly into the component, not through translation.
- (i) **Dialog.Close** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Dialog.Close](../leboncoin-spark-web/spark-ui-components-dialog-close.md) | `bits-ui` | 82.4 |
| [Dialog.Content](../leboncoin-spark-web/spark-ui-components-dialog-content.md) | `bits-ui` | 83.2 |
| [Dialog.Portal](../leboncoin-spark-web/spark-ui-components-dialog-portal.md) | `bits-ui` | 68.6 |
| Dialog.Root | `bits-ui` | _not audited_ |
| [Dialog.Trigger](../leboncoin-spark-web/spark-ui-components-dialog-trigger.md) | `bits-ui` | 82.4 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title FocusScopeScrollTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FocusScopeScrollTest: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipSafePolygonIntermediateTargetTest: [0.82, 0.55]
    DropdownMenuTooltipTriggerTest: [0.76, 0.55]
    ComboboxTriggerInputTest +1 tied: [0.18, 0.87]
    DialogScrollbarGutterTest: [0.16, 0.17]
    PopoverScrollJitterTest: [0.12, 0.17]
    TooltipTetherGapTest: [0.10, 0.10]
    TooltipTetherTest: [0.10, 0.55]
    TooltipSingletonEdgeTest: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [TooltipSafePolygonIntermediateTargetTest](tests-tooltipsafepolygonintermediatetargettest.md) |
| 0.11 | 1 | [DropdownMenuTooltipTriggerTest](tests-dropdownmenutooltiptriggertest.md) |
| 0.16 | 2 | [ComboboxTriggerInputTest](tests-comboboxtriggerinputtest.md), [SelectChildTriggerTest](tests-selectchildtriggertest.md) |
| 0.16 | 1 | [DialogScrollbarGutterTest](tests-dialogscrollbarguttertest.md) |
| 0.16 | 1 | [PopoverScrollJitterTest](tests-popoverscrolljittertest.md) |
| 0.16 | 1 | [TooltipTetherGapTest](tests-tooltiptethergaptest.md) |
| 0.16 | 1 | [TooltipTetherTest](tests-tooltiptethertest.md) |
| 0.16 | 1 | [TooltipSingletonEdgeTest](tests-tooltipsingletonedgetest.md) |
| 0.16 | 1 | [LinkPreviewTest](tests-linkpreviewtest.md) |
| 0.17 | 1 | [TooltipForceMountTest](tests-tooltipforcemounttest.md) |
| 0.17 | 1 | [AvatarTest](tests-avatartest.md) |
| 0.17 | 1 | [TooltipSingletonControlledTest](tests-tooltipsingletoncontrolledtest.md) |
| 0.17 | 1 | [LinkPreviewForceMountTest](tests-linkpreviewforcemounttest.md) |
| 0.17 | 1 | [TooltipScrollContainerTest](tests-tooltipscrollcontainertest.md) |
| 0.17 | 1 | [TooltipSingletonTest](tests-tooltipsingletontest.md) |
| 0.18 | 1 | [PopoverOverlayTest](tests-popoveroverlaytest.md) |
| 0.18 | 1 | [SwitchTest](tests-switchtest.md) |
| 0.18 | 1 | [DialogNestedTest](tests-dialognestedtest.md) |
| 0.18 | 1 | [PopoverTest](tests-popovertest.md) |
| 0.18 | 1 | [PopoverEditorToolbarTest](tests-popovereditortoolbartest.md) |
| 0.19 | 1 | [ToggleTest](tests-toggletest.md) |
| 0.19 | 1 | [CollapsibleHiddenUntilFoundTest](tests-collapsiblehiddenuntilfoundtest.md) |
| 0.19 | 1 | [TooltipTest](tests-tooltiptest.md) |
| 0.19 | 2 | [MeterTest](tests-metertest.md), [ProgressTest](tests-progresstest.md) |
| 0.20 | 1 | [DialogAlertDialogNestedTest](tests-dialogalertdialognestedtest.md) |
| 0.20 | 1 | [DialogSingleFocusableTest](tests-dialogsinglefocusabletest.md) |
| 0.20 | 1 | [TooltipSingletonForceMountTest](tests-tooltipsingletonforcemounttest.md) |
| 0.21 | 1 | [CollapsibleTest](tests-collapsibletest.md) |
| 0.21 | 1 | [DialogShadowFieldTest](tests-dialogshadowfieldtest.md) |
| 0.21 | 1 | [CollapsibleForceMountTest](tests-collapsibleforcemounttest.md) |
| 0.21 | 1 | [DialogIntegrationTest](tests-dialogintegrationtest.md) |
| 0.22 | 2 | [DateFieldTest](tests-datefieldtest.md), [TimeFieldTest](tests-timefieldtest.md) |
| 0.22 | 1 | [SelectValueLabelPersistSingleTest](tests-selectvaluelabelpersistsingletest.md) |
| 0.22 | 1 | [PopoverForceMountTest](tests-popoverforcemounttest.md) |
| 0.22 | 1 | [SelectValueLabelPersistTest](tests-selectvaluelabelpersisttest.md) |
| 0.22 | 2 | [ToggleGroupMultiTest](tests-togglegroupmultitest.md), [ToggleGroupTest](tests-togglegrouptest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/utilities/focus-scope/focus-scope-scroll-test.svelte`
- Read on 2026-12-02
- Fingerprint `661767dd0a02`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
