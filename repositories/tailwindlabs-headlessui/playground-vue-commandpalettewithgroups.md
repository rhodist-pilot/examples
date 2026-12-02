---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/command-palette-with-groups.vue:CommandPaletteWithGroups
name: CommandPaletteWithGroups
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.82
dimensions:
  accessibility: 0.3
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 0.8639
  documentation: 0
  i18n: 0.48
  performance: 0.7778
  resilience: 0.5
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - image-name
  - keyboard-operability
  - pluralization
  - small-dependency-tree
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/command-palette.vue:CommandPalette
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-countries.vue:ComboboxCountries
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-open-on-focus.vue:ComboboxOpenOnFocus
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-with-pure-tailwind.vue:ComboboxWithPureTailwind
  - tailwindlabs/headlessui#playgrounds/vue/src/components/listbox/multiple-elements.vue:MultipleElements
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ab3bb152c90b
---

# CommandPaletteWithGroups

[← all components](../../README.md) · 57.8 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CommandPaletteWithGroups
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["CommandPaletteWithGroups"]{0.300, 1.000, 1.000, 0.000, 0.000, 0.778, 1.000, 0.864, 0.480, 0.500, 0.750, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 30%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 78% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 86% |
| Internationalization | 0.04 | 50% | 1 of 2 | 48%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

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
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

23 elements, nested 12 deep: 1 interactive, 3 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   └─ div
      └─ Combobox                      slot: default
         └─ div
            ├─ ComboboxInput
            └─ div
               ├─ ComboboxOptions
               │  ├─ div               text from prop
               │  └─ ComboboxOption    slot: default
               │     └─ div
               │        ├─ img
               │        ├─ span        text from prop
               │        └─ span        when active is true
               │           └─ svg
               │              └─ path
               ├─ div                  name "No person selected"  ·  when people is empty
               └─ div                  when people has items and activeOption is true
                  └─ div
                     └─ div
                        ├─ img
                        ├─ div         text from prop
                        └─ div         name "Obviously cool person"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **ComboboxInput** — Interactive, with no accessible name.
- (!) **ComboboxInput** — Responds to pointer input but not to the keyboard.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Combobox](headlessui-vue-combobox.md) | `@headlessui/vue` | 74.1 |
| [ComboboxInput](headlessui-vue-comboboxinput.md) | `@headlessui/vue` | 76.4 |
| [ComboboxOption](headlessui-vue-comboboxoption.md) | `@headlessui/vue` | 75.2 |
| [ComboboxOptions](headlessui-vue-comboboxoptions.md) | `@headlessui/vue` | 77.9 |

## How it compares

```mermaid
quadrantChart
    title CommandPaletteWithGroups
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CommandPaletteWithGroups: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandPalette: [0.82, 0.48]
    ComboboxCountries +2 tied: [0.39, 0.51]
    MultipleElements · playground-vue: [0.31, 0.74]
    VirtualExample: [0.29, 0.28]
    ComboboxVirtualWithEmptyStates: [0.20, 0.65]
    SimpleTabs: [0.10, 0.90]
    Home · playground-react +1 tied: [0.09, 0.19]
    MultiSelect · playground-vue: [0.08, 0.80]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [CommandPalette](playground-vue-commandpalette.md) |
| 0.16 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.19 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.20 | 1 | [VirtualExample](playground-vue-virtualexample.md) |
| 0.23 | 1 | [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) |
| 0.26 | 1 | [SimpleTabs](playground-vue-simpletabs.md) |
| 0.26 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.26 | 1 | [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) |
| 0.26 | 1 | [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) |
| 0.27 | 1 | [Form](playground-vue-form.md) |
| 0.27 | 1 | [MenuWithTransition](playground-vue-menuwithtransition.md) |
| 0.27 | 1 | [Menu](playground-vue-menu.md) |
| 0.27 | 1 | [Listbox](playground-vue-listbox.md) |
| 0.27 | 1 | [Tabs](playground-vue-tabs.md) |
| 0.27 | 1 | [RadioGroup](playground-vue-radiogroup.md) |
| 0.28 | 1 | [MultiSelect · playground-vue](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) |
| 0.28 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) |
| 0.29 | 2 | [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.29 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.29 | 1 | [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.29 | 2 | [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md), [MenuWithPopper](playground-vue-menuwithpopper.md) |
| 0.30 | 1 | [CardAir](../huntabyte-bits-ui/docs-cardair.md) |
| 0.30 | 1 | [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.30 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.30 | 1 | [ExampleMenu](playground-react-examplemenu.md) |
| 0.31 | 1 | [AppearExample](playground-react-appearexample.md) |
| 0.31 | 1 | [LinearCommand](../huntabyte-bits-ui/docs-linearcommand.md) |
| 0.31 | 1 | [Switch](playground-vue-switch.md) |
| 0.32 | 1 | [Home · playground-vue](playground-vue-home.md) |
| 0.32 | 1 | [Popover](playground-vue-popover.md) |
| 0.32 | 1 | [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) |
| 0.32 | 1 | [Layout](playground-vue-layout.md) |
| 0.32 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.32 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md), [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/combobox/command-palette-with-groups.vue`
- Read on 2026-12-02
- Fingerprint `ab3bb152c90b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
