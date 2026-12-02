---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/dialog/dialog.vue:Dialog
name: Dialog
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 52.8
dimensions:
  accessibility: 0.75
  api-design: 0.5
  code-quality: 0.816
  composition: 0.75
  dependencies: 0.8639
  documentation: 0
  i18n: 0
  performance: 0
  resilience: null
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
  - few-runtime-dependencies
  - import-hygiene
  - keyboard-operability
  - lint-compliance
  - small-dependency-tree
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/dialog.tsx:Home
  - tailwindlabs/headlessui#playgrounds/vue/src/components/menu/multiple-elements.vue:MultipleElements
  - tailwindlabs/headlessui#playgrounds/vue/src/components/menu/menu-with-transition-and-popper.vue:MenuWithTransitionAndPopper
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combobox/combobox-virtual-with-empty-states.tsx:Home
  - tailwindlabs/headlessui#playgrounds/vue/src/components/menu/menu-with-transition.vue:MenuWithTransition
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 070481a5205c
---

# Dialog

[← all components](../../README.md) · 52.8 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Dialog"]{0.750, 1.000, 0.500, 0.000, 0.000, 0.000, 0.816, 0.864, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 · 3 could not be checked | 0%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 82% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 86% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 15 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Lint violations | Code Quality | 40% | The component's code meets the organization's lint rules. | Fix the 4 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## What the linter found

4 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `playgrounds/vue/src/components/dialog/dialog.vue:194` | `vue/no-reserved-component-names` | error | Name "Dialog" is reserved in HTML. |
| `playgrounds/vue/src/components/dialog/dialog.vue:234` | `vue/no-reserved-component-names` | error | Name "Button" is reserved in HTML. |
| `playgrounds/vue/src/components/dialog/dialog.vue:236` | `vue/no-reserved-component-names` | error | Name "Dialog" is reserved in HTML. |
| `playgrounds/vue/src/components/dialog/dialog.vue:240` | `vue/no-reserved-component-names` | error | Name "Menu" is reserved in HTML. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

45 elements, nested 17 deep: 4 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ Button                                     name "Toggle!"
└─ Button                                     name "Show nested"
Nested                                        when nested is true
TransitionRoot
└─ Dialog
   └─ div
      └─ div
         ├─ TransitionChild
         │  └─ div
         └─ TransitionChild
            ├─ span                           name "​"  ·  aria-hidden="true"
            └─ DialogPanel
               ├─ div
               │  └─ div
               │     ├─ div
               │     │  └─ svg                aria-hidden="true"
               │     │     └─ path
               │     └─ div
               │        ├─ DialogTitle        name "Deactivate account"
               │        └─ div
               │           ├─ p               name "Are you sure you want to deactivate your accoun…"
               │           ├─ div
               │           │  └─ Menu
               │           │     ├─ MenuButton
               │           │     │  ├─ span   name "Choose a reason"
               │           │     │  └─ svg
               │           │     │     └─ path
               │           │     └─ TransitionRoot
               │           │        └─ Portal
               │           │           └─ MenuItems
               │           │              ├─ div
               │           │              │  ├─ p name "Signed in as"
               │           │              │  └─ p name "tom@example.com"
               │           │              ├─ div
               │           │              │  ├─ MenuItem name "Account settings"
               │           │              │  ├─ MenuItem name "Support"
               │           │              │  ├─ MenuItem name "New feature (soon)"
               │           │              │  └─ MenuItem name "License"
               │           │              └─ div
               │           │                 └─ MenuItem name "Sign out"
               │           └─ Flatpickr
               └─ div
                  ├─ Button                   name "Deactivate"
                  └─ Button                   name "Cancel"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (i) **DialogTitle** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](playground-vue-button.md) | `../Button.vue` | 72.9 |
| [Dialog](headlessui-vue-dialog.md) | `@headlessui/vue` | 73.1 |
| [DialogPanel](headlessui-vue-dialogpanel.md) | `@headlessui/vue` | 80.4 |
| [DialogTitle](headlessui-vue-dialogtitle.md) | `@headlessui/vue` | 77.9 |
| Flatpickr | `vue-flatpickr-component` | _not audited_ |
| [Menu](headlessui-vue-menu.md) | `@headlessui/vue` | 79.3 |
| [MenuButton](headlessui-vue-menubutton.md) | `@headlessui/vue` | 83.8 |
| [MenuItem](headlessui-vue-menuitem.md) | `@headlessui/vue` | 81.4 |
| [MenuItems](headlessui-vue-menuitems.md) | `@headlessui/vue` | 81.0 |
| Nested | — | _not audited_ |
| [Portal](headlessui-vue-portal.md) | `@headlessui/vue` | 78.2 |
| [TransitionChild](headlessui-vue-transitionchild.md) | `@headlessui/vue` | 75.7 |
| [TransitionRoot](headlessui-vue-transitionroot.md) | `@headlessui/vue` | 77.3 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dialog: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.82, 0.53]
    MultipleElements · playground-vue: [0.33, 0.82]
    MenuWithTransitionAndPopper: [0.27, 0.90]
    Home · playground-react: [0.20, 0.39]
    MenuWithTransition: [0.19, 0.80]
    Menu: [0.18, 0.79]
    Home · playground-react: [0.09, 0.55]
    Home · playground-react: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) |
| 0.26 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) |
| 0.26 | 1 | [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) |
| 0.27 | 1 | [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.27 | 1 | [MenuWithTransition](playground-vue-menuwithtransition.md) |
| 0.27 | 1 | [Menu](playground-vue-menu.md) |
| 0.28 | 1 | [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.28 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.29 | 1 | [ExampleMenu](playground-react-examplemenu.md) |
| 0.29 | 1 | [AppearExample](playground-react-appearexample.md) |
| 0.29 | 2 | [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md), [MenuWithPopper](playground-vue-menuwithpopper.md) |
| 0.30 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.31 | 1 | [DropdownWithAdjacentButtons](../leboncoin-spark-web/spark-dropdownwithadjacentbuttons.md) |
| 0.31 | 1 | [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) |
| 0.31 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md), [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) |
| 0.31 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.32 | 1 | [Home · playground-react](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) |
| 0.32 | 2 | [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.32 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.32 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.33 | 1 | [Listbox](playground-vue-listbox.md) |
| 0.33 | 1 | [Example](playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.33 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.33 | 1 | [Tabs](playground-vue-tabs.md) |
| 0.33 | 1 | [PopoverDemoOverlay](../huntabyte-bits-ui/docs-popoverdemooverlay.md) |
| 0.33 | 1 | [PopoverDemo](../huntabyte-bits-ui/docs-popoverdemo.md) |
| 0.33 | 1 | [Popover](playground-vue-popover.md) |
| 0.34 | 1 | [ComboboxWithinDialog](../leboncoin-spark-web/spark-comboboxwithindialog.md) |
| 0.34 | 1 | [BitsConfigTest](../sveltejs-kit/tests-bitsconfigtest.md) |
| 0.34 | 1 | [App](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.34 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.34 | 1 | [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) |
| 0.34 | 1 | [CommandPalette](playground-vue-commandpalette.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/dialog/dialog.vue`
- Read on 2026-12-02
- Fingerprint `070481a5205c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
