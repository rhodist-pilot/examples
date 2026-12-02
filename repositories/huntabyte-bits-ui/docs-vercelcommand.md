---
component: huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/vercel-command.svelte:VercelCommand
name: VercelCommand
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.89
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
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
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - error-containment
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/linear/linear-command.svelte:LinearCommand
  - sveltejs/kit#tests/src/tests/context-menu/context-menu-rapid-test.svelte:ContextMenuRapidTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-multiple.svelte:SliderDemoMultiple
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-thumb-labels.svelte:SliderDemoThumbLabels
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-tick-labels.svelte:SliderDemoTickLabels
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a4c59abf9000
---

# VercelCommand

[← all components](../../README.md) · 57.9 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title VercelCommand
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["VercelCommand"]{1.000, 0.500, 0.000, 0.000, 1.000, 1.000, 1.000, 0.000, 0.500, 0.375, 1.000}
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
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

10 elements, nested 5 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ Command.Root
   ├─ div
   │  └─ div               text from computed  ·  when pages is true
   ├─ Command.Input
   └─ Command.List
      └─ Command.Viewport
         ├─ Command.Empty  "No results found."
         ├─ Home           when activePage is 'home'
         └─ Projects       when activePage is 'projects'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Command.Empty** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Command.Empty | `bits-ui` | _not audited_ |
| Command.Input | `bits-ui` | _not audited_ |
| Command.List | `bits-ui` | _not audited_ |
| Command.Root | `bits-ui` | _not audited_ |
| Command.Viewport | `bits-ui` | _not audited_ |
| [Home](docs-home.md) | `./home.svelte` | 57.0 |
| Projects | `./projects.svelte` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title VercelCommand
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    VercelCommand: [0.93, 0.50] radius: 8, color: #1a7f37
    LinearCommand: [0.82, 0.50]
    ContextMenuRapidTest: [0.65, 0.77]
    SliderDemoMultiple +3 tied: [0.19, 0.37]
    ComboboxPageScrollTest: [0.16, 0.79]
    TooltipDemoCustomAnchor: [0.15, 0.49]
    CommandGridDemo: [0.13, 0.40]
    BitsConfigDirInheritTest: [0.09, 0.90]
    CalendarDemoPresets: [0.08, 0.32]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [LinearCommand](docs-linearcommand.md) |
| 0.13 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.17 | 4 | [SliderDemoMultiple](docs-sliderdemomultiple.md), [SliderDemoThumbLabels](docs-sliderdemothumblabels.md), [SliderDemoTickLabels](docs-sliderdemoticklabels.md), [SliderDemoTicks](docs-sliderdemoticks.md) |
| 0.18 | 1 | [ComboboxPageScrollTest](../sveltejs-kit/tests-comboboxpagescrolltest.md) |
| 0.18 | 1 | [TooltipDemoCustomAnchor](docs-tooltipdemocustomanchor.md) |
| 0.18 | 1 | [CommandGridDemo](docs-commandgriddemo.md) |
| 0.18 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.18 | 1 | [CalendarDemoPresets](docs-calendardemopresets.md) |
| 0.18 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.18 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.19 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.19 | 1 | [ToggleDemo](docs-toggledemo.md) |
| 0.19 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |
| 0.19 | 1 | [SwitchDemo](docs-switchdemo.md) |
| 0.19 | 1 | [DateRangePickerDemo](docs-daterangepickerdemo.md) |
| 0.20 | 2 | [DateFieldDemo](docs-datefielddemo.md), [TimeFieldDemo](docs-timefielddemo.md) |
| 0.20 | 1 | [SliderDemoCustomSteps](docs-sliderdemocustomsteps.md) |
| 0.20 | 1 | [AccordionDemoHorizontalCards](docs-accordiondemohorizontalcards.md) |
| 0.20 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.20 | 2 | [DateRangeFieldDemo](docs-daterangefielddemo.md), [TimeRangeFieldDemo](docs-timerangefielddemo.md) |
| 0.21 | 2 | [CheckboxDemo](docs-checkboxdemo.md), [LabelDemo](docs-labeldemo.md) |
| 0.21 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.21 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.21 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.22 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.22 | 1 | [OpenInStackblitz](docs-openinstackblitz.md) |
| 0.22 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.22 | 4 | [SelectDemo](docs-selectdemo.md), [SelectDemoAutoScrollDelay](docs-selectdemoautoscrolldelay.md), [SelectDemoCustomValue](docs-selectdemocustomvalue.md), [SelectDemoMultiple](docs-selectdemomultiple.md) |
| 0.22 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.22 | 1 | [MobileNav](docs-mobilenav.md) |
| 0.22 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/examples/command/vercel/vercel-command.svelte`
- Read on 2026-12-02
- Fingerprint `a4c59abf9000`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
