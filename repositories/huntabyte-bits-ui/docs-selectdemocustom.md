---
component: huntabyte/bits-ui#docs/src/lib/components/demos/select-demo-custom.svelte:SelectDemoCustom
name: SelectDemoCustom
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 54.35
dimensions:
  accessibility: null
  api-design: 0.3
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9314
  resilience: 0.25
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - pluralization
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/homepage/home-select.svelte:HomeSelect
  - sveltejs/kit#tests/src/tests/select/select-viewport-test.svelte:SelectViewportTest
  - sveltejs/kit#tests/src/tests/accordion/accordion-multi-test.svelte:AccordionMultiTest
  - sveltejs/kit#tests/src/tests/accordion/accordion-single-test.svelte:AccordionSingleTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-custom.svelte:AccordionDemoCustom
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 29e13ac3fc7b
---

# SelectDemoCustom

[← all components](../../README.md) · 54.4 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SelectDemoCustom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectDemoCustom"]{1.000, 0.300, 0.000, 0.000, 0.931, 0.938, 1.000, 0.000, 0.250, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 30%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 93% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 25%, below threshold |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, contentProps. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: value, contentProps. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

13 elements, nested 5 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Select.Root
├─ Select.Trigger
│  ├─ Palette
│  ├─ Select.Value
│  └─ CaretUpDown
└─ Select.Portal
   └─ Select.Content
      ├─ Select.ScrollUpButton
      │  └─ CaretDoubleUp
      ├─ Select.Viewport
      │  └─ Select.Item           when themes is true
      └─ Select.ScrollDownButton
         └─ CaretDoubleDown
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CaretDoubleDown](../haruaki07-phosphor-svelte/c/phosphor-svelte-caretdoubledown.md) | `phosphor-svelte/lib/CaretDoubleDown` | 58.8 |
| [CaretDoubleUp](../haruaki07-phosphor-svelte/c/phosphor-svelte-caretdoubleup.md) | `phosphor-svelte/lib/CaretDoubleUp` | 58.8 |
| [CaretUpDown](../haruaki07-phosphor-svelte/c/phosphor-svelte-caretupdown.md) | `phosphor-svelte/lib/CaretUpDown` | 58.8 |
| [Palette](../haruaki07-phosphor-svelte/p/phosphor-svelte-palette.md) | `phosphor-svelte/lib/Palette` | 58.8 |
| Select.Content | `bits-ui` | _not audited_ |
| [Select.Item](../leboncoin-spark-web/spark-ui-components-select-item.md) | `bits-ui` | 81.3 |
| Select.Portal | `bits-ui` | _not audited_ |
| Select.Root | `bits-ui` | _not audited_ |
| Select.ScrollDownButton | `bits-ui` | _not audited_ |
| Select.ScrollUpButton | `bits-ui` | _not audited_ |
| [Select.Trigger](../leboncoin-spark-web/spark-ui-components-select-trigger.md) | `bits-ui` | 77.5 |
| [Select.Value](../leboncoin-spark-web/spark-ui-components-select-value.md) | `bits-ui` | 75.0 |
| Select.Viewport | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) | 58.0 |

## How it compares

```mermaid
quadrantChart
    title SelectDemoCustom
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SelectDemoCustom: [0.93, 0.50] radius: 8, color: #1a7f37
    HomeSelect: [0.82, 0.67]
    SelectViewportTest: [0.70, 0.87]
    AccordionMultiTest +1 tied: [0.59, 0.90]
    AccordionDemoCustom: [0.51, 0.59]
    DateRangeFieldSpreadPropsTest +2 tied: [0.23, 0.84]
    DatePickerSpreadPropsTest +1 tied: [0.22, 0.86]
    SelectDemo +3 tied: [0.21, 0.49]
    PreviewSwitch: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [HomeSelect](docs-homeselect.md) |
| 0.14 | 1 | [SelectViewportTest](../sveltejs-kit/tests-selectviewporttest.md) |
| 0.15 | 2 | [AccordionMultiTest](../sveltejs-kit/tests-accordionmultitest.md), [AccordionSingleTest](../sveltejs-kit/tests-accordionsingletest.md) |
| 0.15 | 1 | [AccordionDemoCustom](docs-accordiondemocustom.md) |
| 0.17 | 3 | [DateRangeFieldSpreadPropsTest](../sveltejs-kit/tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](../sveltejs-kit/tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](../sveltejs-kit/tests-timerangefieldspreadpropstest.md) |
| 0.17 | 2 | [DatePickerSpreadPropsTest](../sveltejs-kit/tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](../sveltejs-kit/tests-timefieldspreadpropstest.md) |
| 0.17 | 4 | [SelectDemo](docs-selectdemo.md), [SelectDemoAutoScrollDelay](docs-selectdemoautoscrolldelay.md), [SelectDemoCustomValue](docs-selectdemocustomvalue.md), [SelectDemoMultiple](docs-selectdemomultiple.md) |
| 0.18 | 1 | [PreviewSwitch](docs-previewswitch.md) |
| 0.18 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.18 | 6 | [RangeCal](docs-rangecal.md), [RangeCalendarDemo](docs-rangecalendardemo.md), [RangeCalendarDemoExcludeDisabled](docs-rangecalendardemoexcludedisabled.md), [RangeCalendarDemoMax](docs-rangecalendardemomax.md), [RangeCalendarDemoMin](docs-rangecalendardemomin.md), [RangeCalendarDemoMinMax](docs-rangecalendardemominmax.md) |
| 0.18 | 1 | [SelectDemoTransition](docs-selectdemotransition.md) |
| 0.18 | 1 | [DateFieldDemoCustom](docs-datefielddemocustom.md) |
| 0.19 | 1 | [AccordionSingleForceMountTest](../sveltejs-kit/tests-accordionsingleforcemounttest.md) |
| 0.19 | 1 | [RatingGroupDemoCustom](docs-ratinggroupdemocustom.md) |
| 0.19 | 1 | [SelectHiddenInput](bits-ui-selecthiddeninput.md) |
| 0.19 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |
| 0.19 | 1 | [CommandRerenderTest](../sveltejs-kit/tests-commandrerendertest.md) |
| 0.20 | 1 | [Combobox](docs-combobox.md) |
| 0.20 | 3 | [DateField](docs-datefield.md), [TooltipDemoSingleton](docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](docs-tooltipdemosingletonforcemount.md) |
| 0.20 | 1 | [TooltipTetherRegistryTest](../sveltejs-kit/tests-tooltiptetherregistrytest.md) |
| 0.20 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.20 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |
| 0.21 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.21 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.21 | 1 | [TooltipDemoCustom](docs-tooltipdemocustom.md) |
| 0.21 | 1 | [TooltipPopoverTest](../sveltejs-kit/tests-tooltippopovertest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/select-demo-custom.svelte`
- Read on 2026-12-02
- Fingerprint `29e13ac3fc7b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
