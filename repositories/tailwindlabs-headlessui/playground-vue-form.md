---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/combinations/form.vue:Form
name: Form
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 64.04
dimensions:
  accessibility: 0.8846
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 0.8639
  documentation: 0
  i18n: 0.2909
  performance: 0.7778
  resilience: 0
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
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - keyboard-operability
  - pluralization
  - small-dependency-tree
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/listbox/multi-select.vue:MultiSelect
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/multi-select.vue:MultiSelect
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-countries.vue:ComboboxCountries
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-open-on-focus.vue:ComboboxOpenOnFocus
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-with-pure-tailwind.vue:ComboboxWithPureTailwind
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 312c2ea1b40f
---

# Form

[← all components](../../README.md) · 64.0 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Form
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Form"]{0.885, 1.000, 1.000, 0.000, 0.000, 0.778, 1.000, 0.864, 0.291, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 88% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 78% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 86% |
| Internationalization | 0.04 | 50% | 0 of 2 | 29%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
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
| Translatable text | Internationalization | 36% | Every piece of text the component shows can be translated. | Wrap the 6 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

65 elements, nested 15 deep: 4 interactive, 0 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ form                                       onSubmit
   ├─ div
   │  ├─ Section                              name "Switch"
   │  │  ├─ Section                           name "Single value"
   │  │  │  └─ SwitchGroup
   │  │  │     ├─ SwitchLabel                 name "Enable notifications"
   │  │  │     └─ Switch
   │  │  │        └─ span
   │  │  └─ Section                           name "Multiple values"
   │  │     ├─ SwitchGroup
   │  │     │  ├─ SwitchLabel                 name "Apple"
   │  │     │  └─ Switch
   │  │     │     └─ span
   │  │     └─ SwitchGroup
   │  │        ├─ SwitchLabel                 name "Banana"
   │  │        └─ Switch
   │  │           └─ span
   │  ├─ Section                              name "Radio Group"
   │  │  └─ RadioGroup
   │  │     └─ div
   │  │        └─ RadioGroupOption
   │  │           └─ div
   │  │              ├─ div
   │  │              │  └─ span               text from prop
   │  │              └─ div
   │  │                 └─ svg
   │  │                    └─ path
   │  ├─ Section                              name "Listbox"
   │  │  └─ div
   │  │     └─ Listbox                        slot: default
   │  │        └─ div
   │  │           ├─ span
   │  │           │  └─ ListboxButton
   │  │           │     ├─ span               text from computed
   │  │           │     └─ span
   │  │           │        └─ svg
   │  │           │           └─ path
   │  │           └─ div
   │  │              └─ ListboxOptions
   │  │                 └─ ListboxOption
   │  │                    ├─ span            text from prop
   │  │                    └─ span
   │  │                       └─ svg
   │  │                          └─ path
   │  └─ Section                              name "Combobox"
   │     └─ div
   │        └─ Combobox                       slot: default
   │           └─ div
   │              └─ div
   │                 ├─ ComboboxInput
   │                 └─ div
   │                    └─ div
   │                       └─ ComboboxOptions
   │                          └─ ComboboxOption
   │                             ├─ span      text from prop
   │                             └─ span
   │                                └─ svg
   │                                   └─ path
   ├─ div
   │  ├─ button                               name "Submit"
   │  └─ button                               name "Reset"
   └─ div
      ├─ span                                 name "Form data (entries):"
      └─ pre                                  text from i18n
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **SwitchLabel** — Text written directly into the component, not through translation.
- (i) **SwitchLabel** — Text written directly into the component, not through translation.
- (i) **SwitchLabel** — Text written directly into the component, not through translation.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (!) **Combobox** — Responds to pointer input but not to the keyboard.
- (!) **ComboboxInput** — Interactive, with no accessible name.
- (!) **ComboboxInput** — Responds to pointer input but not to the keyboard.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (i) **button** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Combobox](headlessui-vue-combobox.md) | `@headlessui/vue` | 74.1 |
| [ComboboxInput](headlessui-vue-comboboxinput.md) | `@headlessui/vue` | 76.4 |
| [ComboboxOption](headlessui-vue-comboboxoption.md) | `@headlessui/vue` | 75.2 |
| [ComboboxOptions](headlessui-vue-comboboxoptions.md) | `@headlessui/vue` | 77.9 |
| [Listbox](headlessui-vue-listbox.md) | `@headlessui/vue` | 77.7 |
| [ListboxButton](headlessui-vue-listboxbutton.md) | `@headlessui/vue` | 83.1 |
| [ListboxOption](headlessui-vue-listboxoption.md) | `@headlessui/vue` | 78.3 |
| [ListboxOptions](headlessui-vue-listboxoptions.md) | `@headlessui/vue` | 81.1 |
| [RadioGroup](headlessui-vue-radiogroup.md) | `@headlessui/vue` | 79.8 |
| [RadioGroupOption](headlessui-vue-radiogroupoption.md) | `@headlessui/vue` | 79.8 |
| Section | — | _not audited_ |
| [Switch](headlessui-vue-switch.md) | `@headlessui/vue` | 80.9 |
| [SwitchGroup](headlessui-vue-switchgroup.md) | `@headlessui/vue` | 81.9 |
| [SwitchLabel](../leboncoin-spark-web/spark-ui-components-switchlabel.md) | `@headlessui/vue` | 78.3 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Form: [0.93, 0.50] radius: 8, color: #1a7f37
    MultiSelect · playground-vue: [0.82, 0.50]
    MultiSelect · playground-vue: [0.82, 0.52]
    ComboboxCountries +2 tied: [0.37, 0.28]
    MultipleElements · playground-vue: [0.26, 0.46]
    VirtualExample: [0.16, 0.10]
    CommandPaletteWithGroups: [0.13, 0.27]
    CommandPalette: [0.11, 0.26]
    App · playground-react: [0.08, 0.14]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) |
| 0.18 | 1 | [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) |
| 0.24 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.25 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.26 | 1 | [VirtualExample](playground-vue-virtualexample.md) |
| 0.27 | 1 | [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) |
| 0.27 | 1 | [CommandPalette](playground-vue-commandpalette.md) |
| 0.28 | 1 | [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-form-app.md) |
| 0.28 | 1 | [Popover](playground-vue-popover.md) |
| 0.30 | 1 | [RadioGroup](playground-vue-radiogroup.md) |
| 0.31 | 1 | [Example](playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.31 | 2 | [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.31 | 1 | [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.31 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.32 | 1 | [App · playground-react](playground-react-transitions-full-page-examples-layout-with-sidebar-07624f9d-app.md) |
| 0.33 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) |
| 0.33 | 1 | [AppearExample](playground-react-appearexample.md) |
| 0.33 | 1 | [Home · playground-react](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) |
| 0.33 | 1 | [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) |
| 0.33 | 2 | [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md), [MenuWithPopper](playground-vue-menuwithpopper.md) |
| 0.33 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.34 | 1 | [SimpleTabs](playground-vue-simpletabs.md) |
| 0.34 | 1 | [MenuWithTransition](playground-vue-menuwithtransition.md) |
| 0.34 | 1 | [Menu](playground-vue-menu.md) |
| 0.34 | 1 | [Listbox](playground-vue-listbox.md) |
| 0.34 | 2 | [Home · playground-react](playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.34 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.34 | 1 | [Tabs](playground-vue-tabs.md) |
| 0.34 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-popover-popover-home.md) |
| 0.34 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.35 | 1 | [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.35 | 1 | [FocusTrap](playground-vue-focustrap.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/combinations/form.vue`
- Read on 2026-12-02
- Fingerprint `312c2ea1b40f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
