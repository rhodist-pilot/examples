---
component: huntabyte/bits-ui#docs/src/lib/components/homepage/home-slider.svelte:HomeSlider
name: HomeSlider
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 60.67
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9167
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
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
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-multiple.svelte:SliderDemoMultiple
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-thumb-labels.svelte:SliderDemoThumbLabels
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-tick-labels.svelte:SliderDemoTickLabels
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-ticks.svelte:SliderDemoTicks
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-custom-steps.svelte:SliderDemoCustomSteps
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 63868e3f76be
---

# HomeSlider

[← all components](../../README.md) · 60.7 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title HomeSlider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["HomeSlider"]{1.000, 0.800, 0.000, 0.000, 1.000, 0.917, 1.000, 0.000, 0.500, 0.375, 1.000}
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
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 48% | The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ Slider.Root
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Slider.Root | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [CardAir](docs-cardair.md) | 52.0 |

## How it compares

```mermaid
quadrantChart
    title HomeSlider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    HomeSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderDemoMultiple +3 tied: [0.82, 0.40]
    SliderDemoCustomSteps: [0.34, 0.40]
    ContextMenuRapidTest: [0.31, 0.58]
    RangeCal +5 tied: [0.20, 0.33]
    CheckboxDemo +1 tied: [0.10, 0.45]
    BorderIllustrationView +2 tied: [0.09, 0.90]
    LabeledSwitchGroupExample: [0.08, 0.55]
    Loader: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 4 | [SliderDemoMultiple](docs-sliderdemomultiple.md), [SliderDemoThumbLabels](docs-sliderdemothumblabels.md), [SliderDemoTickLabels](docs-sliderdemoticklabels.md), [SliderDemoTicks](docs-sliderdemoticks.md) |
| 0.18 | 1 | [SliderDemoCustomSteps](docs-sliderdemocustomsteps.md) |
| 0.18 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.19 | 6 | [RangeCal](docs-rangecal.md), [RangeCalendarDemo](docs-rangecalendardemo.md), [RangeCalendarDemoExcludeDisabled](docs-rangecalendardemoexcludedisabled.md), [RangeCalendarDemoMax](docs-rangecalendardemomax.md), [RangeCalendarDemoMin](docs-rangecalendardemomin.md), [RangeCalendarDemoMinMax](docs-rangecalendardemominmax.md) |
| 0.19 | 2 | [CheckboxDemo](docs-checkboxdemo.md), [LabelDemo](docs-labeldemo.md) |
| 0.19 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.19 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.20 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.20 | 1 | [SwitchDemo](docs-switchdemo.md) |
| 0.20 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.20 | 1 | [ToggleDemo](docs-toggledemo.md) |
| 0.20 | 2 | [DateFieldDemo](docs-datefielddemo.md), [TimeFieldDemo](docs-timefielddemo.md) |
| 0.21 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.21 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.21 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |
| 0.21 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.21 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.21 | 1 | [Combobox.SelectedItems](../leboncoin-spark-web/spark-ui-components-combobox-selecteditems.md) |
| 0.21 | 1 | [ComboboxPageScrollTest](../sveltejs-kit/tests-comboboxpagescrolltest.md) |
| 0.21 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.22 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.22 | 1 | [CollapsibleMountAnimationTest](../sveltejs-kit/tests-collapsiblemountanimationtest.md) |
| 0.22 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.22 | 1 | [CalendarDemoPresets](docs-calendardemopresets.md) |
| 0.22 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.22 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/homepage/home-slider.svelte`
- Read on 2026-12-02
- Fingerprint `63868e3f76be`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
