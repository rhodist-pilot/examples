---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/multi-select.vue:MultiSelect
name: MultiSelect
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 64.68
dimensions:
  accessibility: 0.8077
  api-design: 1
  code-quality: 0.8947
  composition: 0.75
  dependencies: 0.8639
  documentation: 0
  i18n: 0.32
  performance: 0.7778
  resilience: 0.5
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
  - error-containment
  - few-runtime-dependencies
  - keyboard-operability
  - no-debug-output
  - pluralization
  - semantic-elements
  - small-dependency-tree
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/listbox/multi-select.vue:MultiSelect
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combinations/form.vue:Form
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/command-palette-with-groups.vue:CommandPaletteWithGroups
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/command-palette.vue:CommandPalette
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/_virtual-example.vue:VirtualExample
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 801ac80dd076
---

# MultiSelect

[← all components](../../README.md) · 64.7 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MultiSelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["MultiSelect"]{0.808, 1.000, 1.000, 0.000, 0.000, 0.778, 0.895, 0.864, 0.320, 0.500, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 4 | 81% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 78% |
| Code Quality | 0.08 | 70% | 7 of 8 | 89% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 86% |
| Internationalization | 0.04 | 50% | 0 of 2 | 32%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 1 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Translatable text | Internationalization | 40% | Every piece of text the component shows can be translated. | Wrap the 3 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Keyboard operability | Accessibility | 67% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

28 elements, nested 13 deep: 3 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   └─ div
      └─ form                             onSubmit
         ├─ Combobox
         │  ├─ ComboboxLabel              name "Assigned to"
         │  └─ div
         │     ├─ span
         │     │  └─ div
         │     │     ├─ span
         │     │     │  ├─ span           name "Empty"  ·  when activePersons is empty
         │     │     │  ├─ span
         │     │     │  │  ├─ span        text from prop
         │     │     │  │  └─ svg
         │     │     │  │     └─ path
         │     │     │  └─ ComboboxInput  onFocus
         │     │     └─ ComboboxButton
         │     │        └─ svg
         │     │           └─ path
         │     └─ div
         │        └─ ComboboxOptions
         │           └─ ComboboxOption    slot: default
         │              └─ li
         │                 ├─ span        text from prop
         │                 └─ span        when selected is true
         │                    └─ svg
         │                       └─ path
         └─ button                        name "Submit"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **ComboboxLabel** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (!) **svg** — Interactive, with no accessible name.
- (!) **svg** — Responds to pointer input but not to the keyboard.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (!) **ComboboxInput** — Interactive, with no accessible name.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Combobox](headlessui-vue-combobox.md) | `@headlessui/vue` | 74.1 |
| [ComboboxButton](headlessui-vue-comboboxbutton.md) | `@headlessui/vue` | 80.7 |
| [ComboboxInput](headlessui-vue-comboboxinput.md) | `@headlessui/vue` | 76.4 |
| [ComboboxLabel](headlessui-vue-comboboxlabel.md) | `@headlessui/vue` | 78.3 |
| [ComboboxOption](headlessui-vue-comboboxoption.md) | `@headlessui/vue` | 75.2 |
| [ComboboxOptions](headlessui-vue-comboboxoptions.md) | `@headlessui/vue` | 77.9 |

## How it compares

```mermaid
quadrantChart
    title MultiSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MultiSelect · playground-vue: [0.93, 0.50] radius: 8, color: #1a7f37
    MultiSelect · playground-vue: [0.82, 0.48]
    Form: [0.41, 0.48]
    CommandPaletteWithGroups: [0.18, 0.26]
    CommandPalette: [0.17, 0.25]
    VirtualExample: [0.17, 0.10]
    ComboboxCountries +2 tied: [0.14, 0.27]
    App · playground-react: [0.09, 0.14]
    MultipleElements · playground-vue: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) |
| 0.18 | 1 | [Form](playground-vue-form.md) |
| 0.28 | 1 | [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) |
| 0.28 | 1 | [CommandPalette](playground-vue-commandpalette.md) |
| 0.28 | 1 | [VirtualExample](playground-vue-virtualexample.md) |
| 0.29 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.31 | 1 | [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-form-app.md) |
| 0.31 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.32 | 1 | [Popover](playground-vue-popover.md) |
| 0.33 | 1 | [Listbox](playground-vue-listbox.md) |
| 0.34 | 1 | [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) |
| 0.34 | 1 | [Example](playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.34 | 1 | [RadioGroup](playground-vue-radiogroup.md) |
| 0.34 | 2 | [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.34 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.34 | 1 | [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.35 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.35 | 1 | [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) |
| 0.35 | 1 | [App · playground-react](playground-react-transitions-full-page-examples-layout-with-sidebar-07624f9d-app.md) |
| 0.36 | 1 | [AppearExample](playground-react-appearexample.md) |
| 0.36 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) |
| 0.36 | 1 | [Home · playground-react](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) |
| 0.37 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.37 | 2 | [Home · playground-react](playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.37 | 1 | [MenuWithTransition](playground-vue-menuwithtransition.md) |
| 0.37 | 1 | [Menu](playground-vue-menu.md) |
| 0.37 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-popover-popover-home.md) |
| 0.37 | 1 | [RaycastCommand](../huntabyte-bits-ui/docs-raycastcommand.md) |
| 0.37 | 1 | [SimpleTabs](playground-vue-simpletabs.md) |
| 0.37 | 2 | [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md), [MenuWithPopper](playground-vue-menuwithpopper.md) |
| 0.37 | 1 | [FocusTrap](playground-vue-focustrap.md) |
| 0.37 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.38 | 1 | [Home · playground-react](playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.38 | 1 | [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/combobox/multi-select.vue`
- Read on 2026-12-02
- Fingerprint `801ac80dd076`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
