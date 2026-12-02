---
component: sveltejs/kit#tests/src/tests/popover/popover-hover-test.svelte:PopoverHoverTest
name: PopoverHoverTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 70.82
dimensions:
  accessibility: 1
  api-design: 0.3056
  code-quality: 1
  composition: 0.6
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.3333
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - form-integration
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/popover/popover-force-mount-test.svelte:PopoverForceMountTest
  - sveltejs/kit#tests/src/tests/select/select-value-label-persist-test.svelte:SelectValueLabelPersistTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-tether-test.svelte:TooltipTetherTest
  - sveltejs/kit#tests/src/tests/dialog/dialog-test.svelte:DialogTest
  - sveltejs/kit#tests/src/tests/alert-dialog/alert-dialog-test.svelte:AlertDialogTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9aeebe9d4c92
---

# PopoverHoverTest

[← all components](../../README.md) · 70.8 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PopoverHoverTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PopoverHoverTest"]{1.000, 1.000, 0.306, 0.000, 0.831, 1.000, 1.000, 1.000, 0.000, 0.333, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 5 | 31%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open, triggerProps, contentProps. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 5 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: open, triggerProps, contentProps. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 6 deep: 3 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
main
├─ div
│  ├─ Popover.Root
│  │  ├─ Popover.Trigger      "trigger"
│  │  └─ Popover.Portal
│  │     └─ Popover.Content
│  │        ├─ div            name "content"
│  │        ├─ button         name "focusable button"
│  │        ├─ input          name "input"
│  │        └─ Popover.Close  "close"
│  └─ button                  text from computed
└─ div                        name "outside"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Popover.Trigger** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.
- (i) **Popover.Close** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Popover.Close | `bits-ui` | _not audited_ |
| [Popover.Content](../leboncoin-spark-web/spark-ui-components-popover-content.md) | `bits-ui` | 79.6 |
| [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) | `bits-ui` | 73.2 |
| Popover.Root | `bits-ui` | _not audited_ |
| [Popover.Trigger](../leboncoin-spark-web/spark-ui-components-popover-trigger.md) | `bits-ui` | 77.3 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PopoverHoverTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopoverHoverTest: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverForceMountTest: [0.82, 0.59]
    SelectValueLabelPersistTest: [0.63, 0.56]
    TooltipTetherTest: [0.46, 0.69]
    DialogTest: [0.41, 0.90]
    AlertDialogTest: [0.38, 0.90]
    TooltipSingletonEdgeTest: [0.22, 0.69]
    TooltipSingletonControlledTest: [0.14, 0.69]
    PopoverOverlayTest: [0.08, 0.71]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [PopoverForceMountTest](tests-popoverforcemounttest.md) |
| 0.22 | 1 | [SelectValueLabelPersistTest](tests-selectvaluelabelpersisttest.md) |
| 0.22 | 1 | [TooltipTetherTest](tests-tooltiptethertest.md) |
| 0.23 | 1 | [DialogTest](tests-dialogtest.md) |
| 0.23 | 1 | [AlertDialogTest](tests-alertdialogtest.md) |
| 0.23 | 1 | [TooltipSingletonEdgeTest](tests-tooltipsingletonedgetest.md) |
| 0.24 | 1 | [TooltipSingletonControlledTest](tests-tooltipsingletoncontrolledtest.md) |
| 0.24 | 1 | [PopoverOverlayTest](tests-popoveroverlaytest.md) |
| 0.24 | 1 | [TooltipTest](tests-tooltiptest.md) |
| 0.24 | 1 | [CollapsibleHiddenUntilFoundTest](tests-collapsiblehiddenuntilfoundtest.md) |
| 0.24 | 1 | [PopoverTest](tests-popovertest.md) |
| 0.24 | 1 | [PopoverEditorToolbarTest](tests-popovereditortoolbartest.md) |
| 0.24 | 1 | [LinkPreviewTest](tests-linkpreviewtest.md) |
| 0.24 | 1 | [TooltipForceMountTest](tests-tooltipforcemounttest.md) |
| 0.25 | 2 | [AlertDialogForceMountTest](tests-alertdialogforcemounttest.md), [DialogForceMountTest](tests-dialogforcemounttest.md) |
| 0.25 | 1 | [LinkPreviewForceMountTest](tests-linkpreviewforcemounttest.md) |
| 0.25 | 2 | [ContextMenuForceMountTest](tests-contextmenuforcemounttest.md), [DropdownMenuForceMountTest](tests-dropdownmenuforcemounttest.md) |
| 0.26 | 1 | [DatePickerTest](tests-datepickertest.md) |
| 0.26 | 1 | [SelectTest](tests-selecttest.md) |
| 0.26 | 1 | [DateRangePickerTest](tests-daterangepickertest.md) |
| 0.26 | 1 | [FocusScopeScrollTest](tests-focusscopescrolltest.md) |
| 0.26 | 2 | [ComboboxTriggerInputTest](tests-comboboxtriggerinputtest.md), [SelectChildTriggerTest](tests-selectchildtriggertest.md) |
| 0.26 | 1 | [RatingGroupTest](tests-ratinggrouptest.md) |
| 0.26 | 1 | [PinInputTest](tests-pininputtest.md) |
| 0.26 | 1 | [ComboboxTest](tests-comboboxtest.md) |
| 0.26 | 1 | [ToolbarTest](tests-toolbartest.md) |
| 0.27 | 1 | [NavigationMenuTest](tests-navigationmenutest.md) |
| 0.28 | 1 | [AvatarTest](tests-avatartest.md) |
| 0.28 | 1 | [SelectForceMountTest](tests-selectforcemounttest.md) |
| 0.28 | 1 | [CalendarTest](tests-calendartest.md) |
| 0.28 | 2 | [DateFieldTest](tests-datefieldtest.md), [TimeFieldTest](tests-timefieldtest.md) |
| 0.28 | 1 | [CollapsibleTest](tests-collapsibletest.md) |
| 0.28 | 1 | [ComboboxForceMountTest](tests-comboboxforcemounttest.md) |
| 0.28 | 1 | [DropdownMenuTooltipTriggerTest](tests-dropdownmenutooltiptriggertest.md) |
| 0.28 | 1 | [TabsTest](tests-tabstest.md) |
| 0.29 | 1 | [TooltipSafePolygonIntermediateTargetTest](tests-tooltipsafepolygonintermediatetargettest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/popover/popover-hover-test.svelte`
- Read on 2026-12-02
- Fingerprint `9aeebe9d4c92`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
