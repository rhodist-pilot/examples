---
component: sveltejs/kit#tests/src/tests/slider/slider-test-multi.svelte:SliderTestMulti
name: SliderTestMulti
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 65.19
dimensions:
  accessibility: null
  api-design: 0.2857
  code-quality: 0.9625
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.2143
  security: 1
  testing: 0.74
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
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - state-coverage
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/slider/slider-many-steps-test.svelte:SliderManyStepsTest
  - sveltejs/kit#tests/src/tests/slider/slider-test-with-labels.svelte:SliderTestWithLabels
  - sveltejs/kit#tests/src/tests/pagination/pagination-test.svelte:PaginationTest
  - sveltejs/kit#tests/src/tests/slider/slider-range-test.svelte:SliderRangeTest
  - sveltejs/kit#tests/src/tests/separator/separator-test.svelte:SeparatorTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e4b29adb19dc
---

# SliderTestMulti

[← all components](../../README.md) · 65.2 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SliderTestMulti
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SliderTestMulti"]{1.000, 0.286, 0.000, 0.740, 1.000, 0.963, 1.000, 0.000, 0.214, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 29%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 96% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 21%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, min, max, step, resetMin, resetMax, resetStep. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: value, min, max, step, resetMin, resetMax, resetStep. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input defaults | API Design | 43% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 43% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `tests/src/tests/slider/slider-test-multi.svelte:30` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
main
└─ Slider.Root
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Slider.Root | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SliderTestMulti
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SliderTestMulti: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderManyStepsTest: [0.82, 0.75]
    SliderTestWithLabels: [0.79, 0.62]
    PaginationTest: [0.66, 0.74]
    SliderRangeTest: [0.53, 0.36]
    SeparatorTest: [0.20, 0.80]
    CalendarMultiTest: [0.19, 0.64]
    SelectValueChildrenMultiTest +1 tied: [0.18, 0.90]
    ToggleGroupMultiTest +1 tied: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.05 | 1 | [SliderManyStepsTest](tests-slidermanystepstest.md) |
| 0.06 | 1 | [SliderTestWithLabels](tests-slidertestwithlabels.md) |
| 0.08 | 1 | [PaginationTest](tests-paginationtest.md) |
| 0.11 | 1 | [SliderRangeTest](tests-sliderrangetest.md) |
| 0.18 | 1 | [SeparatorTest](tests-separatortest.md) |
| 0.18 | 1 | [CalendarMultiTest](tests-calendarmultitest.md) |
| 0.18 | 2 | [SelectValueChildrenMultiTest](tests-selectvaluechildrenmultitest.md), [SelectValueChildTest](tests-selectvaluechildtest.md) |
| 0.20 | 2 | [ToggleGroupMultiTest](tests-togglegroupmultitest.md), [ToggleGroupTest](tests-togglegrouptest.md) |
| 0.20 | 2 | [AccordionMultiTest](tests-accordionmultitest.md), [AccordionSingleTest](tests-accordionsingletest.md) |
| 0.20 | 1 | [RatingGroupDemoCustom](../huntabyte-bits-ui/docs-ratinggroupdemocustom.md) |
| 0.21 | 1 | [DateRangeFieldTest](tests-daterangefieldtest.md) |
| 0.21 | 1 | [SelectViewportTest](tests-selectviewporttest.md) |
| 0.21 | 1 | [TooltipSingletonForceMountTest](tests-tooltipsingletonforcemounttest.md) |
| 0.21 | 2 | [DatePickerSpreadPropsTest](tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](tests-timefieldspreadpropstest.md) |
| 0.21 | 3 | [DateRangeFieldSpreadPropsTest](tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](tests-timerangefieldspreadpropstest.md) |
| 0.23 | 1 | [AccordionSingleForceMountTest](tests-accordionsingleforcemounttest.md) |
| 0.23 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.23 | 1 | [TooltipSingletonTest](tests-tooltipsingletontest.md) |
| 0.23 | 1 | [SwitchTest](tests-switchtest.md) |
| 0.24 | 1 | [RadioGroupPopoverTest](tests-radiogrouppopovertest.md) |
| 0.24 | 1 | [AvatarTest](tests-avatartest.md) |
| 0.24 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.24 | 2 | [MeterTest](tests-metertest.md), [ProgressTest](tests-progresstest.md) |
| 0.24 | 1 | [TimeRangeFieldTest](tests-timerangefieldtest.md) |
| 0.24 | 3 | [DateField](../huntabyte-bits-ui/docs-datefield.md), [TooltipDemoSingleton](../huntabyte-bits-ui/docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](../huntabyte-bits-ui/docs-tooltipdemosingletonforcemount.md) |
| 0.24 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.24 | 1 | [ToggleTest](tests-toggletest.md) |
| 0.24 | 2 | [CalendarDemo](../huntabyte-bits-ui/docs-calendardemo.md), [CalendarDemoMax](../huntabyte-bits-ui/docs-calendardemomax.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/slider/slider-test-multi.svelte`
- Read on 2026-12-02
- Fingerprint `e4b29adb19dc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
