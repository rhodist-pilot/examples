---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/tabs/tabs.vue:Tabs
name: Tabs
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 65.42
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.9633
  composition: 0.75
  dependencies: 0.8639
  documentation: 0
  i18n: 0.4
  performance: 0.7778
  resilience: 0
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
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - pluralization
  - small-dependency-tree
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/tabs/simple-tabs.vue:SimpleTabs
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-countries.vue:ComboboxCountries
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-open-on-focus.vue:ComboboxOpenOnFocus
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-with-pure-tailwind.vue:ComboboxWithPureTailwind
  - tailwindlabs/headlessui#playgrounds/vue/src/components/switch/switch.vue:Switch
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 44df6eaa6510
---

# Tabs

[← all components](../../README.md) · 65.4 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tabs
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Tabs"]{1.000, 1.000, 1.000, 0.000, 0.000, 0.778, 0.963, 0.864, 0.400, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 78% |
| Code Quality | 0.08 | 70% | 8 of 8 | 96% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 86% |
| Internationalization | 0.04 | 50% | 1 of 2 | 40%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `playgrounds/vue/src/components/tabs/tabs.vue:74` | `vue/no-reserved-component-names` | error | Name "Switch" is reserved. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

13 elements, nested 5 deep: 0 interactive, 1 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ SwitchGroup
│  ├─ SwitchLabel  name "Manual keyboard activation"
│  └─ Switch       slot: default
│     └─ span
└─ TabGroup
   ├─ TabList
   │  └─ Tab       slot: default
   │     ├─ span   text from prop
   │     ├─ small  name "(disabled)"  ·  when tab.disabled is true
   │     └─ span   aria-hidden="true"
   └─ TabPanels
      └─ TabPanel  text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **SwitchLabel** — Text written directly into the component, not through translation.
- (i) **small** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Switch](headlessui-vue-switch.md) | `@headlessui/vue` | 80.9 |
| [SwitchGroup](headlessui-vue-switchgroup.md) | `@headlessui/vue` | 81.9 |
| [SwitchLabel](../leboncoin-spark-web/spark-ui-components-switchlabel.md) | `@headlessui/vue` | 78.3 |
| [Tab](headlessui-vue-tab.md) | `@headlessui/vue` | 82.8 |
| [TabGroup](headlessui-vue-tabgroup.md) | `@headlessui/vue` | 79.9 |
| [TabList](headlessui-vue-tablist.md) | `@headlessui/vue` | 81.2 |
| [TabPanel](headlessui-vue-tabpanel.md) | `@headlessui/vue` | 83.7 |
| [TabPanels](headlessui-vue-tabpanels.md) | `@headlessui/vue` | 79.5 |

## How it compares

```mermaid
quadrantChart
    title Tabs
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    SimpleTabs: [0.82, 0.55]
    ComboboxCountries +2 tied: [0.29, 0.10]
    Switch: [0.25, 0.38]
    Listbox: [0.25, 0.33]
    Menu: [0.24, 0.36]
    MenuWithTransition: [0.24, 0.38]
    MultipleElements · playground-vue: [0.10, 0.36]
    MenuWithTransitionAndPopper: [0.08, 0.58]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [SimpleTabs](playground-vue-simpletabs.md) |
| 0.23 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.23 | 1 | [Switch](playground-vue-switch.md) |
| 0.24 | 1 | [Listbox](playground-vue-listbox.md) |
| 0.24 | 1 | [Menu](playground-vue-menu.md) |
| 0.24 | 1 | [MenuWithTransition](playground-vue-menuwithtransition.md) |
| 0.26 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.26 | 1 | [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) |
| 0.27 | 1 | [VirtualExample](playground-vue-virtualexample.md) |
| 0.27 | 1 | [CommandPalette](playground-vue-commandpalette.md) |
| 0.27 | 1 | [Disclosure](playground-vue-disclosure.md) |
| 0.27 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.27 | 1 | [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) |
| 0.27 | 1 | [ExampleMenu](playground-react-examplemenu.md) |
| 0.27 | 1 | [CalendarDemoPresets](../huntabyte-bits-ui/docs-calendardemopresets.md) |
| 0.27 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.27 | 1 | [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.28 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.28 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.28 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.28 | 1 | [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) |
| 0.28 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.28 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) |
| 0.29 | 2 | [DataAttrsValueContent](../huntabyte-bits-ui/docs-dataattrsvaluecontent.md), [PropsTypeContent](../huntabyte-bits-ui/docs-propstypecontent.md) |
| 0.29 | 1 | [ConfirmContent](../ant-design-ant-design/antd-confirmcontent.md) |
| 0.29 | 2 | [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md), [MenuWithPopper](playground-vue-menuwithpopper.md) |
| 0.29 | 2 | [RatingGroupDemoNoHover](../huntabyte-bits-ui/docs-ratinggroupdemonohover.md), [RatingGroupDemoRtl](../huntabyte-bits-ui/docs-ratinggroupdemortl.md) |
| 0.29 | 1 | [TextColorPreview](../leboncoin-spark-web/spark-textcolorpreview.md) |
| 0.29 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.29 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.30 | 1 | [InputOTP.Slot](../leboncoin-spark-web/spark-ui-components-inputotp-slot.md) |
| 0.30 | 1 | [OutlineColorPreview](../leboncoin-spark-web/spark-outlinecolorpreview.md) |
| 0.30 | 1 | [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) |
| 0.30 | 1 | [BackgroundColorPreview](../leboncoin-spark-web/spark-backgroundcolorpreview.md) |
| 0.30 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/tabs/tabs.vue`
- Read on 2026-12-02
- Fingerprint `44df6eaa6510`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
