---
component: huntabyte/bits-ui#docs/src/lib/components/demos/time-field-demo-custom.svelte:TimeFieldDemoCustom
name: TimeFieldDemoCustom
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 55.51
dimensions:
  accessibility: null
  api-design: 0.25
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.375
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
  - error-containment
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - state-coverage
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/date-field-demo-custom.svelte:DateFieldDemoCustom
  - huntabyte/bits-ui#docs/src/lib/components/demos/select-demo-custom.svelte:SelectDemoCustom
  - huntabyte/bits-ui#docs/src/routes/(docs)/sink/combobox.svelte:Combobox
  - sveltejs/kit#tests/src/tests/time-range-field/time-range-field-test.svelte:TimeRangeFieldTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-custom.svelte:AccordionDemoCustom
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7a9ef0b8d93a
---

# TimeFieldDemoCustom

[← all components](../../README.md) · 55.5 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TimeFieldDemoCustom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TimeFieldDemoCustom"]{1.000, 0.250, 0.000, 0.000, 1.000, 1.000, 1.000, 0.000, 0.375, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 25%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 38%, below threshold |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: labelText, value, placeholder, name. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: labelText, value, placeholder, name. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TimeField.Root
└─ div
   ├─ TimeField.Label  text from computed
   └─ TimeField.Input
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| TimeField.Input | `bits-ui` | _not audited_ |
| TimeField.Label | `bits-ui` | _not audited_ |
| TimeField.Root | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TimeFieldDemoCustom
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TimeFieldDemoCustom: [0.93, 0.50] radius: 8, color: #1a7f37
    DateFieldDemoCustom: [0.82, 0.50]
    SelectDemoCustom: [0.23, 0.46]
    Combobox: [0.21, 0.42]
    TimeRangeFieldTest: [0.20, 0.76]
    AccordionDemoCustom: [0.11, 0.56]
    AccordionMultiTest +1 tied: [0.10, 0.90]
    CheckboxDemoCustom: [0.08, 0.56]
    SelectViewportTest: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [DateFieldDemoCustom](docs-datefielddemocustom.md) |
| 0.22 | 1 | [SelectDemoCustom](docs-selectdemocustom.md) |
| 0.22 | 1 | [Combobox](docs-combobox.md) |
| 0.23 | 1 | [TimeRangeFieldTest](../sveltejs-kit/tests-timerangefieldtest.md) |
| 0.24 | 1 | [AccordionDemoCustom](docs-accordiondemocustom.md) |
| 0.24 | 2 | [AccordionMultiTest](../sveltejs-kit/tests-accordionmultitest.md), [AccordionSingleTest](../sveltejs-kit/tests-accordionsingletest.md) |
| 0.25 | 1 | [CheckboxDemoCustom](docs-checkboxdemocustom.md) |
| 0.25 | 1 | [SelectViewportTest](../sveltejs-kit/tests-selectviewporttest.md) |
| 0.25 | 6 | [RangeCal](docs-rangecal.md), [RangeCalendarDemo](docs-rangecalendardemo.md), [RangeCalendarDemoExcludeDisabled](docs-rangecalendardemoexcludedisabled.md), [RangeCalendarDemoMax](docs-rangecalendardemomax.md), [RangeCalendarDemoMin](docs-rangecalendardemomin.md), [RangeCalendarDemoMinMax](docs-rangecalendardemominmax.md) |
| 0.25 | 1 | [CalendarMultiTest](../sveltejs-kit/tests-calendarmultitest.md) |
| 0.25 | 1 | [SwitchDemoCustom](docs-switchdemocustom.md) |
| 0.25 | 2 | [DateFieldDemo](docs-datefielddemo.md), [TimeFieldDemo](docs-timefielddemo.md) |
| 0.25 | 1 | [TooltipDemoCustom](docs-tooltipdemocustom.md) |
| 0.25 | 2 | [DatePickerSpreadPropsTest](../sveltejs-kit/tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](../sveltejs-kit/tests-timefieldspreadpropstest.md) |
| 0.25 | 3 | [DateRangeFieldSpreadPropsTest](../sveltejs-kit/tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](../sveltejs-kit/tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](../sveltejs-kit/tests-timerangefieldspreadpropstest.md) |
| 0.25 | 1 | [SelectHiddenInput](bits-ui-selecthiddeninput.md) |
| 0.25 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.25 | 1 | [RatingGroupDemoCustom](docs-ratinggroupdemocustom.md) |
| 0.25 | 1 | [PreviewSwitch](docs-previewswitch.md) |
| 0.25 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |
| 0.26 | 1 | [HomeSelect](docs-homeselect.md) |
| 0.26 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.26 | 1 | [DateRangeFieldTest](../sveltejs-kit/tests-daterangefieldtest.md) |
| 0.26 | 1 | [ListboxSelectedOption](../tailwindlabs-headlessui/headlessui-react-listboxselectedoption.md) |
| 0.26 | 1 | [NzTreeVirtualScrollView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.26 | 2 | [DateRangeFieldDemo](docs-daterangefielddemo.md), [TimeRangeFieldDemo](docs-timerangefielddemo.md) |
| 0.26 | 1 | [HomeSlider](docs-homeslider.md) |
| 0.27 | 1 | [VercelCommand](docs-vercelcommand.md) |
| 0.27 | 1 | [DateRangePickerDemo](docs-daterangepickerdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/time-field-demo-custom.svelte`
- Read on 2026-12-02
- Fingerprint `7a9ef0b8d93a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
