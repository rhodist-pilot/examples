---
component: leboncoin/spark-web#packages/components/src/combobox/ComboboxInput.tsx:Combobox.Input
name: Combobox.Input
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 79.9
dimensions:
  accessibility: 1
  api-design: 0.8571
  code-quality: 0.8626
  composition: 0.6
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.5839
  resilience: 0.1667
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - form-integration
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-bundle
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#e2e/components/form/fields/InputField.tsx:InputField
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownTrigger.tsx:Dropdown.Trigger
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/stepper/StepperExamples.kt:CustomStepper
  - leboncoin/spark-web#packages/components/src/select/SelectTrigger.tsx:Select.Trigger
  - leboncoin/spark-web#packages/components/src/form-field/FormFieldCharactersCount.tsx:FormField.CharactersCount
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a1c679b83cd3
---

# Combobox.Input

[← all components](../../README.md) · 79.9 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Combobox.Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Combobox.Input"]{1.000, 1.000, 0.857, 0.563, 0.800, 0.584, 0.863, 0.635, 1.000, 0.167, 0.600, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 58%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 86% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 17%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, placeholder, value, defaultValue, onValueChange, ref. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Missing optional inputs | Resilience & Error Handling | 17% | Every optional input can be left out without breaking the component. | Add defensive access for the 5 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Bundle size | Performance | 59% | The component's built code stays within the organization's budget for its category. | Raw bundle is 56182 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/combobox/ComboboxInput.tsx:50` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'ctx' |
| `packages/components/src/combobox/ComboboxInput.tsx:56` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'ctx', 'ctx.selectedItem', 'onValueChange', 'ctx.selectedItem.text', and 'ctx.multiple' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ VisuallyHidden  when ariaLabel is true
│  └─ label        text from prop
└─ PopoverTrigger
   └─ input        aria-label="(dynamic)"  ·  aria-invalid="(dynamic)"  ·  aria-describedby="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Fragment](../sveltejs-svelte/svelte-fragment.md) | `react` | 55.4 |
| [VisuallyHidden](spark-ui-components-visuallyhidden.md) | `../visually-hidden` | 64.7 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Home](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) | 49.0 |
| [Home](../tailwindlabs-headlessui/playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) | 49.4 |
| [Home](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) | 49.4 |
| [Home](../tailwindlabs-headlessui/playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md) | 49.4 |
| [Combobox](../huntabyte-bits-ui/docs-combobox.md) | 52.9 |
| [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md) | 53.9 |
| [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) | 53.9 |
| [ComboboxDemoTransition](../huntabyte-bits-ui/docs-comboboxdemotransition.md) | 53.9 |
| [A11yCombobox](spark-a11ycombobox.md) | 56.6 |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | 63.1 |
| [SsrIdsTest](../huntabyte-bits-ui/bits-ui-ssridstest.md) | 65.5 |
| [ComboboxPageScrollTest](../sveltejs-kit/tests-comboboxpagescrolltest.md) | 66.0 |
| [ComboboxForceMountTest](../sveltejs-kit/tests-comboboxforcemounttest.md) | 67.7 |
| [ComboboxMultiTest](../sveltejs-kit/tests-comboboxmultitest.md) | 68.0 |
| [ComboboxTest](../sveltejs-kit/tests-comboboxtest.md) | 68.7 |
| [ComboboxFieldsetDisabledTest](../sveltejs-kit/tests-comboboxfieldsetdisabledtest.md) | 70.8 |

## How it compares

```mermaid
quadrantChart
    title Combobox.Input
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Combobox.Input: [0.93, 0.50] radius: 8, color: #1a7f37
    InputField: [0.82, 0.10]
    Dropdown.Trigger: [0.73, 0.52]
    CustomStepper: [0.71, 0.40]
    Select.Trigger: [0.37, 0.47]
    FormField.CharactersCount: [0.24, 0.53]
    SegmentedControl: [0.23, 0.54]
    Slider: [0.13, 0.57]
    NzSelectSearch: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [InputField](spark-inputfield.md) |
| 0.41 | 1 | [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) |
| 0.41 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.42 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.42 | 1 | [FormField.CharactersCount](spark-ui-components-formfield-characterscount.md) |
| 0.42 | 1 | [SegmentedControl](spark-ui-components-segmentedcontrol.md) |
| 0.43 | 1 | [Slider](spark-ui-components-slider.md) |
| 0.43 | 1 | [NzSelectSearch](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectsearch.md) |
| 0.43 | 1 | [Statistic](../tusen-ai-naive-ui/naive-ui-statistic.md) |
| 0.43 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.43 | 1 | [ColorPreview](../tusen-ai-naive-ui/naive-ui-colorpreview.md) |
| 0.43 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.43 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.43 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.43 | 1 | [Home](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) |
| 0.43 | 1 | [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md) |
| 0.43 | 1 | [TransferFilter](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferfilter-transferfilter.md) |
| 0.43 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.44 | 1 | [Menu.LinkItem](spark-ui-components-menu-linkitem.md) |
| 0.44 | 1 | [Combobox.Trigger](spark-ui-components-combobox-trigger.md) |
| 0.44 | 1 | [DropdownField](spark-dropdownfield.md) |
| 0.44 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.44 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.44 | 1 | [SparkTextEditor](../leboncoin-spark-ios/sparkcomponenttextinput-sparktexteditor.md) |
| 0.45 | 1 | [Dropdown.Divider](spark-ui-components-dropdown-divider.md) |
| 0.45 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.45 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.45 | 2 | [ProgressTrackerHorizontalView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.45 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.45 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.45 | 2 | [ColorHsbInput](../ant-design-ant-design/antd-colorhsbinput.md), [ColorRgbInput](../ant-design-ant-design/antd-colorrgbinput.md) |
| 0.45 | 1 | [Stepper.Input](spark-ui-components-stepper-input.md) |
| 0.45 | 1 | [InputPreset](../tusen-ai-naive-ui/naive-ui-inputpreset.md) |
| 0.45 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.45 | 1 | [PairPreset](../tusen-ai-naive-ui/naive-ui-pairpreset.md) |
| 0.45 | 1 | [Tabs.List](spark-ui-components-tabs-list.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/combobox/ComboboxInput.tsx`
- Read on 2026-12-02
- Fingerprint `a1c679b83cd3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
