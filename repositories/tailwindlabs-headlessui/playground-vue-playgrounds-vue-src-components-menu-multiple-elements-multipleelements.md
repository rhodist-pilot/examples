---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/menu/multiple-elements.vue:MultipleElements
name: MultipleElements
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 63.95
dimensions:
  accessibility: 0.8125
  api-design: 1
  code-quality: 0.9633
  composition: 0.6
  dependencies: 0.8639
  documentation: 0
  i18n: 0
  performance: 0.7778
  resilience: null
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
  - few-runtime-dependencies
  - form-integration
  - labels-from-page
  - small-dependency-tree
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/menu/menu-with-transition.vue:MenuWithTransition
  - tailwindlabs/headlessui#playgrounds/vue/src/components/menu/menu.vue:Menu
  - tailwindlabs/headlessui#playgrounds/vue/src/components/menu/menu-with-transition-and-popper.vue:MenuWithTransitionAndPopper
  - tailwindlabs/headlessui#playgrounds/react/page-examples/menu/menu-with-transition-and-popper.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/menu/menu-with-transition.tsx:Home
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 2f2ed92c17e1
---

# MultipleElements

[← all components](../../README.md) · 64.0 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MultipleElements
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["MultipleElements"]{0.813, 1.000, 1.000, 0.000, 0.000, 0.778, 0.963, 0.864, 0.000, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 81% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 78% |
| Code Quality | 0.08 | 70% | 8 of 8 | 96% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 86% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 16 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `playgrounds/vue/src/components/menu/multiple-elements.vue:108` | `vue/no-reserved-component-names` | error | Name "Menu" is reserved in HTML. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

40 elements, nested 7 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
│  └─ Menu
│     ├─ span
│     │  └─ MenuButton
│     │     ├─ span      name "Options"
│     │     └─ svg
│     │        └─ path
│     └─ MenuItems
│        ├─ div
│        │  ├─ p         name "Signed in as"
│        │  └─ p         name "tom@example.com"
│        ├─ div
│        │  ├─ MenuItem  name "Account settings"
│        │  ├─ MenuItem  name "Support"
│        │  ├─ MenuItem  name "New feature (soon)"
│        │  └─ MenuItem  name "License"
│        └─ div
│           └─ MenuItem  name "Sign out"
├─ div
│  └─ div
│     └─ input           name "you@example.com"
└─ div
   └─ Menu
      ├─ span
      │  └─ MenuButton
      │     ├─ span      name "Options"
      │     └─ svg
      │        └─ path
      └─ MenuItems
         ├─ div
         │  ├─ p         name "Signed in as"
         │  └─ p         name "tom@example.com"
         ├─ div
         │  ├─ MenuItem  name "Account settings"
         │  ├─ MenuItem  name "Support"
         │  ├─ MenuItem  name "New feature (soon)"
         │  └─ MenuItem  name "License"
         └─ div
            └─ MenuItem  name "Sign out"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **span** — Text written directly into the component, not through translation.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Menu](headlessui-vue-menu.md) | `@headlessui/vue` | 79.3 |
| [MenuButton](headlessui-vue-menubutton.md) | `@headlessui/vue` | 83.8 |
| [MenuItem](headlessui-vue-menuitem.md) | `@headlessui/vue` | 81.4 |
| [MenuItems](headlessui-vue-menuitems.md) | `@headlessui/vue` | 81.0 |

## How it compares

```mermaid
quadrantChart
    title MultipleElements
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MultipleElements · playground-vue: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuWithTransition: [0.82, 0.47]
    Menu: [0.81, 0.46]
    MenuWithTransitionAndPopper: [0.48, 0.61]
    Home · playground-react: [0.24, 0.14]
    Home · playground-react: [0.23, 0.10]
    ExampleMenu: [0.21, 0.10]
    MultipleElements · playground-vue: [0.15, 0.46]
    MenuWithFloatingUi +1 tied: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [MenuWithTransition](playground-vue-menuwithtransition.md) |
| 0.15 | 1 | [Menu](playground-vue-menu.md) |
| 0.18 | 1 | [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) |
| 0.20 | 1 | [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.20 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.20 | 1 | [ExampleMenu](playground-react-examplemenu.md) |
| 0.21 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.21 | 2 | [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md), [MenuWithPopper](playground-vue-menuwithpopper.md) |
| 0.23 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.23 | 1 | [Listbox](playground-vue-listbox.md) |
| 0.23 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md), [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) |
| 0.24 | 1 | [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) |
| 0.25 | 1 | [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.26 | 1 | [Dialog](playground-vue-dialog.md) |
| 0.27 | 1 | [AppearExample](playground-react-appearexample.md) |
| 0.28 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.28 | 1 | [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) |
| 0.28 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) |
| 0.28 | 1 | [Tabs](playground-vue-tabs.md) |
| 0.28 | 1 | [CommandPalette](playground-vue-commandpalette.md) |
| 0.29 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.29 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) |
| 0.29 | 1 | [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) |
| 0.29 | 1 | [VirtualExample](playground-vue-virtualexample.md) |
| 0.30 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.30 | 1 | [DropdownWithAdjacentButtons](../leboncoin-spark-web/spark-dropdownwithadjacentbuttons.md) |
| 0.30 | 2 | [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.30 | 1 | [SimpleTabs](playground-vue-simpletabs.md) |
| 0.30 | 1 | [App](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.31 | 1 | [Switch](playground-vue-switch.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.31 | 1 | [Layout](playground-vue-layout.md) |
| 0.31 | 1 | [CollapsibleHiddenUntilFoundDemo](../huntabyte-bits-ui/docs-collapsiblehiddenuntilfounddemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/menu/multiple-elements.vue`
- Read on 2026-12-02
- Fingerprint `2f2ed92c17e1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
