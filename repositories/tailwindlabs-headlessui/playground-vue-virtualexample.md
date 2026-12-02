---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/_virtual-example.vue:VirtualExample
name: VirtualExample
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 53.06
dimensions:
  accessibility: 0.5
  api-design: 0.4
  code-quality: 1
  composition: 0.75
  dependencies: 0.8639
  documentation: 0
  i18n: 0.5714
  performance: 0.7778
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 18
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - pluralization
  - small-dependency-tree
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-countries.vue:ComboboxCountries
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-open-on-focus.vue:ComboboxOpenOnFocus
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-with-pure-tailwind.vue:ComboboxWithPureTailwind
  - tailwindlabs/headlessui#playgrounds/vue/src/components/listbox/multiple-elements.vue:MultipleElements
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/command-palette.vue:CommandPalette
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: eb0f6129830d
---

# VirtualExample

[← all components](../../README.md) · 53.1 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title VirtualExample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["VirtualExample"]{0.500, 1.000, 0.400, 0.000, 0.000, 0.778, 1.000, 0.864, 0.571, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 78% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 86% |
| Internationalization | 0.04 | 50% | 2 of 3 | 57% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: data, initial, virtual. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: data, initial, virtual. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

28 elements, nested 12 deep: 1 interactive, 4 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   ├─ div                              name "Selected timezone:"
   └─ div
      └─ Combobox
         ├─ ComboboxLabel              name "Timezone"
         └─ div
            ├─ span
            │  ├─ ComboboxInput
            │  └─ ComboboxButton
            │     └─ span
            │        └─ svg
            │           └─ path
            └─ div
               ├─ ComboboxOptions      when virtual is false
               │  └─ ComboboxOption    slot: default
               │     └─ li
               │        ├─ span        text from prop
               │        └─ span        when selected is true
               │           └─ svg
               │              └─ path
               └─ ComboboxOptions      slot: default  ·  when virtual is true
                  └─ ComboboxOption    slot: default
                     └─ li
                        ├─ span        text from prop
                        └─ span        when selected is true
                           └─ svg
                              └─ path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **div** — Text written directly into the component, not through translation.
- (i) **ComboboxLabel** — Text written directly into the component, not through translation.
- (!) **ComboboxInput** — Interactive, with no accessible name.
- (!) **ComboboxInput** — Responds to pointer input but not to the keyboard.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.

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
    title VirtualExample
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    VirtualExample: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxCountries +2 tied: [0.82, 0.65]
    MultipleElements · playground-vue: [0.68, 0.80]
    CommandPalette: [0.58, 0.63]
    CommandPaletteWithGroups: [0.57, 0.64]
    Listbox: [0.42, 0.78]
    SimpleTabs: [0.13, 0.90]
    Form: [0.09, 0.83]
    Tabs: [0.08, 0.87]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.18 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.20 | 1 | [CommandPalette](playground-vue-commandpalette.md) |
| 0.20 | 1 | [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) |
| 0.22 | 1 | [Listbox](playground-vue-listbox.md) |
| 0.26 | 1 | [SimpleTabs](playground-vue-simpletabs.md) |
| 0.26 | 1 | [Form](playground-vue-form.md) |
| 0.27 | 1 | [Tabs](playground-vue-tabs.md) |
| 0.27 | 1 | [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) |
| 0.27 | 1 | [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) |
| 0.27 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.28 | 1 | [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) |
| 0.28 | 1 | [RadioGroup](playground-vue-radiogroup.md) |
| 0.28 | 1 | [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) |
| 0.28 | 1 | [MenuWithTransition](playground-vue-menuwithtransition.md) |
| 0.28 | 1 | [Menu](playground-vue-menu.md) |
| 0.29 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) |
| 0.29 | 2 | [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.29 | 2 | [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md), [MenuWithPopper](playground-vue-menuwithpopper.md) |
| 0.29 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.29 | 1 | [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.30 | 3 | [NavigationMenuDemo](../huntabyte-bits-ui/docs-navigationmenudemo.md), [NavigationMenuDemoForceMount](../huntabyte-bits-ui/docs-navigationmenudemoforcemount.md), [NavigationMenuNoHoverDemo](../huntabyte-bits-ui/docs-navigationmenunohoverdemo.md) |
| 0.30 | 1 | [NavigationMenuNoViewportDemo](../huntabyte-bits-ui/docs-navigationmenunoviewportdemo.md) |
| 0.31 | 1 | [NavigationMenuSubmenuDemo](../huntabyte-bits-ui/docs-navigationmenusubmenudemo.md) |
| 0.31 | 1 | [CardAir](../huntabyte-bits-ui/docs-cardair.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.31 | 1 | [Switch](playground-vue-switch.md) |
| 0.31 | 1 | [ExampleMenu](playground-react-examplemenu.md) |
| 0.31 | 1 | [AppearExample](playground-react-appearexample.md) |
| 0.31 | 1 | [NavigationMenuSubmenuViewportDemo](../huntabyte-bits-ui/docs-navigationmenusubmenuviewportdemo.md) |
| 0.32 | 1 | [Layout](playground-vue-layout.md) |
| 0.32 | 1 | [Home · playground-vue](playground-vue-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/combobox/_virtual-example.vue`
- Read on 2026-12-02
- Fingerprint `eb0f6129830d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
