---
component: sveltejs/kit#tests/src/tests/radio-group/radio-group-scroll-layout-test.svelte:RadioGroupScrollLayoutTest
name: RadioGroupScrollLayoutTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 62.48
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: null
findings: 18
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
  - style-overrides
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/context-menu/context-menu-rapid-test.svelte:ContextMenuRapidTest
  - sveltejs/kit#tests/src/tests/dropdown-menu/dropdown-menu-scroll-padding-test.svelte:DropdownMenuScrollPaddingTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/calendar-demo-presets.svelte:CalendarDemoPresets
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/linear/linear-command.svelte:LinearCommand
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/vercel-command.svelte:VercelCommand
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0471d686595a
---

# RadioGroupScrollLayoutTest

[← all components](../../README.md) · 62.5 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RadioGroupScrollLayoutTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioGroupScrollLayoutTest"]{1.000, 0.200, 0.000, 0.780, 1.000, 1.000, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: name. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 5 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: name. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 5 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   ├─ aside
   │  └─ div                 name "Sidebar row"  ·  when rows is true
   └─ main
      ├─ div                 name "Before row"  ·  when rows is true
      ├─ RadioGroup.Root
      │  ├─ RadioGroup.Item  "One"
      │  └─ RadioGroup.Item  "Two"
      └─ div                 name "After row"  ·  when rows is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **div** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **RadioGroup.Item** — Text written directly into the component, not through translation.
- (i) **RadioGroup.Item** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RadioGroup.Item | `bits-ui` | _not audited_ |
| RadioGroup.Root | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title RadioGroupScrollLayoutTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RadioGroupScrollLayoutTest: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuRapidTest: [0.82, 0.63]
    DropdownMenuScrollPaddingTest: [0.58, 0.76]
    CalendarDemoPresets: [0.38, 0.10]
    LinearCommand: [0.35, 0.31]
    VercelCommand: [0.26, 0.31]
    TooltipDemoCustomAnchor: [0.17, 0.29]
    AccordionDemoHorizontalCards: [0.09, 0.36]
    Home · playground-react: [0.08, 0.17]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [ContextMenuRapidTest](tests-contextmenurapidtest.md) |
| 0.22 | 1 | [DropdownMenuScrollPaddingTest](tests-dropdownmenuscrollpaddingtest.md) |
| 0.23 | 1 | [CalendarDemoPresets](../huntabyte-bits-ui/docs-calendardemopresets.md) |
| 0.23 | 1 | [LinearCommand](../huntabyte-bits-ui/docs-linearcommand.md) |
| 0.23 | 1 | [VercelCommand](../huntabyte-bits-ui/docs-vercelcommand.md) |
| 0.24 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.24 | 1 | [AccordionDemoHorizontalCards](../huntabyte-bits-ui/docs-accordiondemohorizontalcards.md) |
| 0.24 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.25 | 1 | [BitsConfigDirInheritTest](tests-bitsconfigdirinherittest.md) |
| 0.25 | 1 | [TailwindIndicator](../huntabyte-bits-ui/docs-tailwindindicator.md) |
| 0.25 | 1 | [ComboboxPageScrollTest](tests-comboboxpagescrolltest.md) |
| 0.25 | 1 | [MobileNav](../huntabyte-bits-ui/docs-mobilenav.md) |
| 0.25 | 1 | [TooltipTetherGapTest](tests-tooltiptethergaptest.md) |
| 0.25 | 4 | [SliderDemoMultiple](../huntabyte-bits-ui/docs-sliderdemomultiple.md), [SliderDemoThumbLabels](../huntabyte-bits-ui/docs-sliderdemothumblabels.md), [SliderDemoTickLabels](../huntabyte-bits-ui/docs-sliderdemoticklabels.md), [SliderDemoTicks](../huntabyte-bits-ui/docs-sliderdemoticks.md) |
| 0.25 | 2 | [RatingGroupDemoNoHover](../huntabyte-bits-ui/docs-ratinggroupdemonohover.md), [RatingGroupDemoRtl](../huntabyte-bits-ui/docs-ratinggroupdemortl.md) |
| 0.26 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.26 | 1 | [DateRangePickerDemo](../huntabyte-bits-ui/docs-daterangepickerdemo.md) |
| 0.26 | 1 | [PopoverScrollJitterTest](tests-popoverscrolljittertest.md) |
| 0.26 | 1 | [DatePickerDemo](../huntabyte-bits-ui/docs-datepickerdemo.md) |
| 0.26 | 1 | [SliderInAccordionTest](tests-sliderinaccordiontest.md) |
| 0.26 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.26 | 1 | [SelectScrollJumpTest](tests-selectscrolljumptest.md) |
| 0.26 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.26 | 1 | [MenubarDemo](../huntabyte-bits-ui/docs-menubardemo.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.26 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.26 | 1 | [DialogScrollbarGutterTest](tests-dialogscrollbarguttertest.md) |
| 0.26 | 2 | [DateRangeFieldDemo](../huntabyte-bits-ui/docs-daterangefielddemo.md), [TimeRangeFieldDemo](../huntabyte-bits-ui/docs-timerangefielddemo.md) |
| 0.26 | 2 | [DateFieldDemo](../huntabyte-bits-ui/docs-datefielddemo.md), [TimeFieldDemo](../huntabyte-bits-ui/docs-timefielddemo.md) |
| 0.26 | 1 | [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) |
| 0.26 | 1 | [AlertDialogDemo](../huntabyte-bits-ui/docs-alertdialogdemo.md) |
| 0.26 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.26 | 1 | [Error](../vercel-next-js/next-error.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/radio-group/radio-group-scroll-layout-test.svelte`
- Read on 2026-12-02
- Fingerprint `0471d686595a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
