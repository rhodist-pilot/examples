---
component: huntabyte/bits-ui#docs/src/lib/components/demos/rating-group-demo-custom.svelte:RatingGroupDemoCustom
name: RatingGroupDemoCustom
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.28
dimensions:
  accessibility: null
  api-design: 0.4
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9724
  resilience: 0.5
  security: 1
  testing: 0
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
  - import-hygiene
  - input-documentation
  - pluralization
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - sveltejs/kit#tests/src/tests/date-picker/date-picker-spread-props-test.svelte:DatePickerSpreadPropsTest
  - sveltejs/kit#tests/src/tests/time-field/time-field-spread-props-test.svelte:TimeFieldSpreadPropsTest
  - sveltejs/kit#tests/src/tests/date-range-field/date-range-field-spread-props-test.svelte:DateRangeFieldSpreadPropsTest
  - sveltejs/kit#tests/src/tests/date-range-picker/date-range-picker-spread-props-test.svelte:DateRangePickerSpreadPropsTest
  - sveltejs/kit#tests/src/tests/time-range-field/time-range-field-spread-props-test.svelte:TimeRangeFieldSpreadPropsTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 28d7b81e10f3
---

# RatingGroupDemoCustom

[← all components](../../README.md) · 57.3 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RatingGroupDemoCustom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RatingGroupDemoCustom"]{1.000, 0.400, 0.000, 0.000, 0.972, 0.938, 1.000, 0.000, 0.500, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 97% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: value. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RatingGroup.Root
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RatingGroup.Root | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title RatingGroupDemoCustom
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RatingGroupDemoCustom: [0.93, 0.50] radius: 8, color: #1a7f37
    DatePickerSpreadPropsTest +1 tied: [0.82, 0.85]
    DateRangeFieldSpreadPropsTest +2 tied: [0.79, 0.82]
    AccordionMultiTest +1 tied: [0.18, 0.90]
    CalendarDemo +6 tied: [0.17, 0.37]
    Projects: [0.14, 0.42]
    DateField +2 tied: [0.13, 0.41]
    ScrollAreaScrollbarAuto +2 tied: [0.09, 0.73]
    MenubarMenu: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 2 | [DatePickerSpreadPropsTest](../sveltejs-kit/tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](../sveltejs-kit/tests-timefieldspreadpropstest.md) |
| 0.04 | 3 | [DateRangeFieldSpreadPropsTest](../sveltejs-kit/tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](../sveltejs-kit/tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](../sveltejs-kit/tests-timerangefieldspreadpropstest.md) |
| 0.11 | 2 | [AccordionMultiTest](../sveltejs-kit/tests-accordionmultitest.md), [AccordionSingleTest](../sveltejs-kit/tests-accordionsingletest.md) |
| 0.11 | 7 | [CalendarDemo](docs-calendardemo.md), [CalendarDemoMax](docs-calendardemomax.md), [CalendarDemoSelects](docs-calendardemoselects.md), [PaginationDemo](docs-paginationdemo.md), [PinInputDemo](docs-pininputdemo.md), [RatingGroupDemo](docs-ratinggroupdemo.md) and 1 more |
| 0.12 | 1 | [Projects](docs-docs-src-lib-components-examples-command-vercel-projects-projects.md) |
| 0.12 | 3 | [DateField](docs-datefield.md), [TooltipDemoSingleton](docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](docs-tooltipdemosingletonforcemount.md) |
| 0.12 | 3 | [ScrollAreaScrollbarAuto](bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](bits-ui-scrollareascrollbarscroll.md) |
| 0.12 | 1 | [MenubarMenu](bits-ui-menubarmenu.md) |
| 0.13 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.13 | 2 | [ScrollAreaScrollbarX](bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](bits-ui-scrollareascrollbary.md) |
| 0.13 | 6 | [CheckboxInput](bits-ui-checkboxinput.md), [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md), [RadioGroupInput](bits-ui-radiogroupinput.md), [RatingGroupInput](bits-ui-ratinggroupinput.md), [SwitchInput](bits-ui-switchinput.md), [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md) |
| 0.13 | 1 | [TooltipTetherRegistryTest](../sveltejs-kit/tests-tooltiptetherregistrytest.md) |
| 0.13 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.13 | 1 | [SelectDemoTransition](docs-selectdemotransition.md) |
| 0.14 | 1 | [SelectViewportTest](../sveltejs-kit/tests-selectviewporttest.md) |
| 0.14 | 1 | [PopoverContent](docs-popovercontent.md) |
| 0.14 | 2 | [PropsBindableBadge](docs-propsbindablebadge.md), [PropsRequiredBadge](docs-propsrequiredbadge.md) |
| 0.15 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.16 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/rating-group-demo-custom.svelte`
- Read on 2026-12-02
- Fingerprint `28d7b81e10f3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
