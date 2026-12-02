---
component: sveltejs/kit#tests/src/tests/collapsible/collapsible-mount-animation-test.svelte:CollapsibleMountAnimationTest
name: CollapsibleMountAnimationTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 67.17
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - accessibility-tests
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
  - sveltejs/kit#tests/src/tests/accordion/accordion-mount-animation-test.svelte:AccordionMountAnimationTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-many-test.svelte:TooltipManyTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-tether-registry-test.svelte:TooltipTetherRegistryTest
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/projects.svelte:Projects
  - huntabyte/bits-ui#docs/src/routes/(docs)/sink/date-field.svelte:DateField
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c7c3a60e0f63
---

# CollapsibleMountAnimationTest

[← all components](../../README.md) · 67.2 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CollapsibleMountAnimationTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CollapsibleMountAnimationTest"]{1.000, 0.800, 0.000, 0.400, 1.000, 1.000, 1.000, 0.000, 0.500, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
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
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: count, busyMs. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Collapsible.Root        when length / count allows
├─ Collapsible.Trigger  "Trigger"
└─ Collapsible.Content  "Content"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Collapsible.Trigger** — Text written directly into the component, not through translation.
- (i) **Collapsible.Content** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Collapsible.Content](../leboncoin-spark-web/spark-ui-components-collapsible-content.md) | `bits-ui` | 84.5 |
| Collapsible.Root | `bits-ui` | _not audited_ |
| [Collapsible.Trigger](../leboncoin-spark-web/spark-ui-components-collapsible-trigger.md) | `bits-ui` | 84.5 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CollapsibleMountAnimationTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CollapsibleMountAnimationTest: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMountAnimationTest: [0.82, 0.64]
    TooltipManyTest: [0.62, 0.64]
    TooltipTetherRegistryTest: [0.21, 0.48]
    Projects: [0.15, 0.14]
    DateField +2 tied: [0.13, 0.14]
    CalendarDemo +6 tied: [0.09, 0.10]
    SelectDemoTransition: [0.09, 0.11]
    CommandFlatScrollTest: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 1 | [AccordionMountAnimationTest](tests-accordionmountanimationtest.md) |
| 0.08 | 1 | [TooltipManyTest](tests-tooltipmanytest.md) |
| 0.13 | 1 | [TooltipTetherRegistryTest](tests-tooltiptetherregistrytest.md) |
| 0.13 | 1 | [Projects](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-vercel-projects-projects.md) |
| 0.14 | 3 | [DateField](../huntabyte-bits-ui/docs-datefield.md), [TooltipDemoSingleton](../huntabyte-bits-ui/docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](../huntabyte-bits-ui/docs-tooltipdemosingletonforcemount.md) |
| 0.14 | 7 | [CalendarDemo](../huntabyte-bits-ui/docs-calendardemo.md), [CalendarDemoMax](../huntabyte-bits-ui/docs-calendardemomax.md), [CalendarDemoSelects](../huntabyte-bits-ui/docs-calendardemoselects.md), [PaginationDemo](../huntabyte-bits-ui/docs-paginationdemo.md), [PinInputDemo](../huntabyte-bits-ui/docs-pininputdemo.md), [RatingGroupDemo](../huntabyte-bits-ui/docs-ratinggroupdemo.md) and 1 more |
| 0.14 | 1 | [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) |
| 0.14 | 1 | [CommandFlatScrollTest](tests-commandflatscrolltest.md) |
| 0.15 | 1 | [AccordionSingleForceMountTest](tests-accordionsingleforcemounttest.md) |
| 0.17 | 2 | [DateFieldDemo](../huntabyte-bits-ui/docs-datefielddemo.md), [TimeFieldDemo](../huntabyte-bits-ui/docs-timefielddemo.md) |
| 0.17 | 4 | [SelectDemo](../huntabyte-bits-ui/docs-selectdemo.md), [SelectDemoAutoScrollDelay](../huntabyte-bits-ui/docs-selectdemoautoscrolldelay.md), [SelectDemoCustomValue](../huntabyte-bits-ui/docs-selectdemocustomvalue.md), [SelectDemoMultiple](../huntabyte-bits-ui/docs-selectdemomultiple.md) |
| 0.18 | 3 | [DateRangeFieldSpreadPropsTest](tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](tests-timerangefieldspreadpropstest.md) |
| 0.18 | 2 | [DatePickerSpreadPropsTest](tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](tests-timefieldspreadpropstest.md) |
| 0.18 | 1 | [RatingGroupDemoCustom](../huntabyte-bits-ui/docs-ratinggroupdemocustom.md) |
| 0.18 | 1 | [DatePickerDemo](../huntabyte-bits-ui/docs-datepickerdemo.md) |
| 0.18 | 2 | [AccordionMultiTest](tests-accordionmultitest.md), [AccordionSingleTest](tests-accordionsingletest.md) |
| 0.18 | 2 | [DialogOpenOnMountTest](tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.18 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.18 | 1 | [ComboboxDemoTransition](../huntabyte-bits-ui/docs-comboboxdemotransition.md) |
| 0.19 | 4 | [RangeCal](../huntabyte-bits-ui/docs-rangecal.md), [RangeCalendarDemo](../huntabyte-bits-ui/docs-rangecalendardemo.md), [RangeCalendarDemoExcludeDisabled](../huntabyte-bits-ui/docs-rangecalendardemoexcludedisabled.md), [RangeCalendarDemoMax](../huntabyte-bits-ui/docs-rangecalendardemomax.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/collapsible/collapsible-mount-animation-test.svelte`
- Read on 2026-12-02
- Fingerprint `c7c3a60e0f63`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
