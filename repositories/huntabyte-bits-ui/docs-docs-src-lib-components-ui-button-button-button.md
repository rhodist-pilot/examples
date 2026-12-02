---
component: huntabyte/bits-ui#docs/src/lib/components/ui/button/button.svelte:Button
name: Button
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 63.75
dimensions:
  accessibility: 1
  api-design: 0.3
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.6567
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - import-hygiene
  - input-defaults
  - input-documentation
  - light-dependencies
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/copy-code-button.svelte:CopyCodeButton
  - tailwindlabs/headlessui#playgrounds/react/components/button.tsx:Button
  - tailwindlabs/headlessui#playgrounds/vue/src/components/Button.vue:Button
  - react-component/tabs#es/TabNavList/AddButton.js:AddButton
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerAccessibilityUIControl.swift:ProgressTrackerAccessibilityUIControl
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3042932b4d1f
---

# Button

[← all components](../../README.md) · 63.8 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Button"]{1.000, 1.000, 0.300, 0.000, 0.000, 0.657, 0.938, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 30%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 66% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class, variant, size, children. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: class, variant, size, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency weight | Performance | 31% | The component delivers little code from outside its own repository. | The component delivers 219.0 KB of code from outside its repository, most of it from tailwind-variants, tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
button
└─ slot  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · docs: [0.93, 0.50] radius: 8, color: #1a7f37
    CopyCodeButton: [0.82, 0.42]
    Button · playground-react: [0.67, 0.42]
    Button · playground-vue: [0.59, 0.82]
    AddButton: [0.49, 0.51]
    ProgressTrackerAccessibilityUIControl: [0.48, 0.90]
    MobileLink: [0.09, 0.41]
    A: [0.08, 0.43]
    DialogClose · radix-ui/react-dialog +1 tied: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [CopyCodeButton](docs-copycodebutton.md) |
| 0.15 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.16 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.18 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.18 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.24 | 1 | [MobileLink](docs-mobilelink.md) |
| 0.24 | 1 | [A](docs-a.md) |
| 0.24 | 2 | [DialogClose · @radix-ui/react-dialog](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose · @radix-ui/react-popover](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.24 | 2 | [MenubarTrigger](bits-ui-menubartrigger.md), [SelectTrigger](bits-ui-selecttrigger.md) |
| 0.24 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.25 | 1 | [MenuTrigger](bits-ui-menutrigger.md) |
| 0.25 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.25 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.26 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.26 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.26 | 2 | [AlertDialogAction](bits-ui-alertdialogaction.md), [PopoverClose · bits-ui](bits-ui-popoverclose.md) |
| 0.26 | 7 | [AlertDialogCancel](bits-ui-alertdialogcancel.md), [CalendarNextButton](bits-ui-calendarnextbutton.md), [CalendarPrevButton](bits-ui-calendarprevbutton.md), [CollapsibleTrigger](bits-ui-collapsibletrigger.md), [ComboboxTrigger](bits-ui-comboboxtrigger.md), [DialogClose · bits-ui](bits-ui-dialogclose.md) and 1 more |
| 0.26 | 1 | [RadioGroupItem](bits-ui-radiogroupitem.md) |
| 0.26 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.26 | 4 | [AccordionTrigger](bits-ui-accordiontrigger.md), [PaginationNextButton](bits-ui-paginationnextbutton.md), [PaginationPrevButton](bits-ui-paginationprevbutton.md), [ToolbarButton](bits-ui-toolbarbutton.md) |
| 0.26 | 1 | [SparkUICard](../leboncoin-spark-ios/spark-sparkuicard.md) |
| 0.26 | 3 | [TabsTrigger](bits-ui-tabstrigger.md), [ToggleGroupItem](bits-ui-togglegroupitem.md), [ToolbarGroupItem](bits-ui-toolbargroupitem.md) |
| 0.26 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.26 | 1 | [PopoverTrigger](bits-ui-popovertrigger.md) |
| 0.26 | 1 | [PaginationPage](bits-ui-paginationpage.md) |
| 0.26 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/ui/button/button.svelte`
- Read on 2026-12-02
- Fingerprint `3042932b4d1f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
