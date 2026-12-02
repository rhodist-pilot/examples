---
component: sveltejs/kit#tests/src/tests/select/select-scroll-buttons-test.svelte:SelectScrollButtonsTest
name: SelectScrollButtonsTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 73
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - input-documentation
  - pluralization
  - state-coverage
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/select/select-settling-content-test.svelte:SelectSettlingContentTest
  - sveltejs/kit#tests/src/tests/select/select-value-label-persist-single-test.svelte:SelectValueLabelPersistSingleTest
  - huntabyte/bits-ui#docs/src/lib/components/homepage/home-select.svelte:HomeSelect
  - sveltejs/kit#tests/src/tests/dialog/dialog-single-focusable-test.svelte:DialogSingleFocusableTest
  - sveltejs/kit#tests/src/tests/dialog/dialog-integration-test.svelte:DialogIntegrationTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d95a1570bb79
---

# SelectScrollButtonsTest

[← all components](../../README.md) · 73.0 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SelectScrollButtonsTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectScrollButtonsTest"]{1.000, 0.833, 0.000, 0.780, 1.000, 1.000, 1.000, 0.000, 0.500, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, overlayScrollButtons, forceMount. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 6 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
main
└─ Select.Root
   ├─ Select.Trigger                 text from computed
   └─ Select.Portal
      └─ Select.Content
         ├─ Select.ScrollUpButton    "up"
         ├─ Select.Viewport
         │  └─ Select.Item           text from computed  ·  when items is true
         └─ Select.ScrollDownButton  "down"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Select.ScrollUpButton** — Text written directly into the component, not through translation.
- (i) **Select.ScrollDownButton** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Select.Content | `bits-ui` | _not audited_ |
| [Select.Item](../leboncoin-spark-web/spark-ui-components-select-item.md) | `bits-ui` | 81.3 |
| Select.Portal | `bits-ui` | _not audited_ |
| Select.Root | `bits-ui` | _not audited_ |
| Select.ScrollDownButton | `bits-ui` | _not audited_ |
| Select.ScrollUpButton | `bits-ui` | _not audited_ |
| [Select.Trigger](../leboncoin-spark-web/spark-ui-components-select-trigger.md) | `bits-ui` | 77.5 |
| Select.Viewport | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SelectScrollButtonsTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SelectScrollButtonsTest: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectSettlingContentTest: [0.82, 0.49]
    SelectValueLabelPersistSingleTest: [0.43, 0.46]
    HomeSelect: [0.31, 0.10]
    DialogSingleFocusableTest: [0.28, 0.41]
    DialogIntegrationTest: [0.26, 0.41]
    SelectScrollJumpTest: [0.25, 0.49]
    DialogScrollbarGutterTest: [0.09, 0.41]
    PopoverScrollJitterTest: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [SelectSettlingContentTest](tests-selectsettlingcontenttest.md) |
| 0.19 | 1 | [SelectValueLabelPersistSingleTest](tests-selectvaluelabelpersistsingletest.md) |
| 0.21 | 1 | [HomeSelect](../huntabyte-bits-ui/docs-homeselect.md) |
| 0.21 | 1 | [DialogSingleFocusableTest](tests-dialogsinglefocusabletest.md) |
| 0.21 | 1 | [DialogIntegrationTest](tests-dialogintegrationtest.md) |
| 0.21 | 1 | [SelectScrollJumpTest](tests-selectscrolljumptest.md) |
| 0.23 | 1 | [DialogScrollbarGutterTest](tests-dialogscrollbarguttertest.md) |
| 0.24 | 1 | [PopoverScrollJitterTest](tests-popoverscrolljittertest.md) |
| 0.24 | 2 | [SelectValueChildrenMultiTest](tests-selectvaluechildrenmultitest.md), [SelectValueChildTest](tests-selectvaluechildtest.md) |
| 0.24 | 1 | [TooltipTetherGapTest](tests-tooltiptethergaptest.md) |
| 0.25 | 1 | [DialogNestedTest](tests-dialognestedtest.md) |
| 0.25 | 1 | [PaginationTest](tests-paginationtest.md) |
| 0.25 | 1 | [TooltipSingletonTest](tests-tooltipsingletontest.md) |
| 0.25 | 1 | [SliderManyStepsTest](tests-slidermanystepstest.md) |
| 0.25 | 1 | [SelectDemoCustom](../huntabyte-bits-ui/docs-selectdemocustom.md) |
| 0.25 | 1 | [SliderRangeTest](tests-sliderrangetest.md) |
| 0.25 | 1 | [TextSelectionLayerTest](tests-textselectionlayertest.md) |
| 0.25 | 1 | [SubCommand](../huntabyte-bits-ui/docs-subcommand.md) |
| 0.25 | 1 | [AccordionSingleForceMountTest](tests-accordionsingleforcemounttest.md) |
| 0.25 | 1 | [DialogAlertDialogNestedTest](tests-dialogalertdialognestedtest.md) |
| 0.26 | 1 | [CommandFlatScrollTest](tests-commandflatscrolltest.md) |
| 0.26 | 1 | [DialogBodyPointerTest](tests-dialogbodypointertest.md) |
| 0.26 | 4 | [SelectDemo](../huntabyte-bits-ui/docs-selectdemo.md), [SelectDemoAutoScrollDelay](../huntabyte-bits-ui/docs-selectdemoautoscrolldelay.md), [SelectDemoCustomValue](../huntabyte-bits-ui/docs-selectdemocustomvalue.md), [SelectDemoMultiple](../huntabyte-bits-ui/docs-selectdemomultiple.md) |
| 0.26 | 1 | [DropdownMenuTooltipTriggerTest](tests-dropdownmenutooltiptriggertest.md) |
| 0.26 | 1 | [SliderTestMulti](tests-slidertestmulti.md) |
| 0.26 | 1 | [TooltipSafePolygonIntermediateTargetTest](tests-tooltipsafepolygonintermediatetargettest.md) |
| 0.26 | 1 | [TooltipManyTest](tests-tooltipmanytest.md) |
| 0.27 | 1 | [SliderInAccordionTest](tests-sliderinaccordiontest.md) |
| 0.27 | 1 | [SelectViewportTest](tests-selectviewporttest.md) |
| 0.27 | 1 | [RadioGroupPopoverTest](tests-radiogrouppopovertest.md) |
| 0.27 | 1 | [ContextMenuTooltipTest](tests-contextmenutooltiptest.md) |
| 0.27 | 1 | [ContextMenuNestedSubmenuTest](tests-contextmenunestedsubmenutest.md) |
| 0.27 | 2 | [AccordionMultiTest](tests-accordionmultitest.md), [AccordionSingleTest](tests-accordionsingletest.md) |
| 0.27 | 1 | [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) |
| 0.27 | 1 | [DatePickerDemo](../huntabyte-bits-ui/docs-datepickerdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/select/select-scroll-buttons-test.svelte`
- Read on 2026-12-02
- Fingerprint `d95a1570bb79`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
