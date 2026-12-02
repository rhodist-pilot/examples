---
component: sveltejs/kit#tests/src/tests/command/command-rerender-test.svelte:CommandRerenderTest
name: CommandRerenderTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 66.82
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - pluralization
  - state-coverage
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-transitions.svelte:AccordionDemoTransitions
  - sveltejs/kit#tests/src/tests/select/select-viewport-test.svelte:SelectViewportTest
  - sveltejs/kit#tests/src/tests/accordion/accordion-multi-test.svelte:AccordionMultiTest
  - sveltejs/kit#tests/src/tests/accordion/accordion-single-test.svelte:AccordionSingleTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo.svelte:AccordionDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5667d2e38df2
---

# CommandRerenderTest

[← all components](../../README.md) · 66.8 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CommandRerenderTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CommandRerenderTest"]{1.000, 0.500, 0.000, 0.740, 1.000, 1.000, 1.000, 0.000, 0.000, 0.750, 1.000}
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
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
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
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 5 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Command.Root
├─ Command.Input
└─ Command.List
   └─ Command.Viewport
      └─ Command.Item   text from computed  ·  when statuses is true
         └─ span        text from computed
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Command.Input | `bits-ui` | _not audited_ |
| Command.Item | `bits-ui` | _not audited_ |
| Command.List | `bits-ui` | _not audited_ |
| Command.Root | `bits-ui` | _not audited_ |
| Command.Viewport | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CommandRerenderTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CommandRerenderTest: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemoTransitions: [0.82, 0.16]
    SelectViewportTest: [0.41, 0.52]
    AccordionMultiTest +1 tied: [0.30, 0.55]
    AccordionDemo: [0.22, 0.16]
    TooltipDemoDelayDuration: [0.17, 0.17]
    ComboboxDemo +1 tied: [0.12, 0.15]
    AccordionDemoCustomItem: [0.09, 0.10]
    DateRangeFieldSpreadPropsTest +2 tied: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [AccordionDemoTransitions](../huntabyte-bits-ui/docs-accordiondemotransitions.md) |
| 0.15 | 1 | [SelectViewportTest](tests-selectviewporttest.md) |
| 0.15 | 2 | [AccordionMultiTest](tests-accordionmultitest.md), [AccordionSingleTest](tests-accordionsingletest.md) |
| 0.16 | 1 | [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) |
| 0.16 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.17 | 2 | [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) |
| 0.17 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.17 | 3 | [DateRangeFieldSpreadPropsTest](tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](tests-timerangefieldspreadpropstest.md) |
| 0.17 | 2 | [DatePickerSpreadPropsTest](tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](tests-timefieldspreadpropstest.md) |
| 0.18 | 1 | [CommandFlatScrollTest](tests-commandflatscrolltest.md) |
| 0.18 | 1 | [CssVarsTable](../huntabyte-bits-ui/docs-cssvarstable.md) |
| 0.18 | 1 | [MenubarMenuTest](tests-menubarmenutest.md) |
| 0.19 | 4 | [SelectDemo](../huntabyte-bits-ui/docs-selectdemo.md), [SelectDemoAutoScrollDelay](../huntabyte-bits-ui/docs-selectdemoautoscrolldelay.md), [SelectDemoCustomValue](../huntabyte-bits-ui/docs-selectdemocustomvalue.md), [SelectDemoMultiple](../huntabyte-bits-ui/docs-selectdemomultiple.md) |
| 0.19 | 1 | [AccordionTestIsolated](tests-accordiontestisolated.md) |
| 0.19 | 1 | [RatingGroupDemoCustom](../huntabyte-bits-ui/docs-ratinggroupdemocustom.md) |
| 0.19 | 1 | [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) |
| 0.19 | 1 | [DataAttrsTable](../huntabyte-bits-ui/docs-dataattrstable.md) |
| 0.19 | 1 | [DropdownMenuDemoNested](../huntabyte-bits-ui/docs-dropdownmenudemonested.md) |
| 0.19 | 1 | [SelectDemoCustom](../huntabyte-bits-ui/docs-selectdemocustom.md) |
| 0.19 | 1 | [Combobox](../huntabyte-bits-ui/docs-combobox.md) |
| 0.20 | 1 | [SliderInAccordionTest](tests-sliderinaccordiontest.md) |
| 0.20 | 1 | [TooltipTetherRegistryTest](tests-tooltiptetherregistrytest.md) |
| 0.20 | 1 | [DatePickerDemo](../huntabyte-bits-ui/docs-datepickerdemo.md) |
| 0.20 | 1 | [AccordionSingleForceMountTest](tests-accordionsingleforcemounttest.md) |
| 0.20 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.20 | 3 | [DateField](../huntabyte-bits-ui/docs-datefield.md), [TooltipDemoSingleton](../huntabyte-bits-ui/docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](../huntabyte-bits-ui/docs-tooltipdemosingletonforcemount.md) |
| 0.20 | 1 | [ComboboxDemoTransition](../huntabyte-bits-ui/docs-comboboxdemotransition.md) |
| 0.20 | 1 | [CalendarDemoPresets](../huntabyte-bits-ui/docs-calendardemopresets.md) |
| 0.21 | 2 | [DateFieldDemo](../huntabyte-bits-ui/docs-datefielddemo.md), [TimeFieldDemo](../huntabyte-bits-ui/docs-timefielddemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/command/command-rerender-test.svelte`
- Read on 2026-12-02
- Fingerprint `5667d2e38df2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
