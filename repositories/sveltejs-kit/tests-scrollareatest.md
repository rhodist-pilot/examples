---
component: sveltejs/kit#tests/src/tests/scroll-area/scroll-area-test.svelte:ScrollAreaTest
name: ScrollAreaTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 62.85
dimensions:
  accessibility: 0.6
  api-design: 0.4
  code-quality: 1
  composition: 0.6
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: null
findings: 19
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - focus-management
  - form-field-name
  - form-integration
  - input-documentation
  - pluralization
  - state-coverage
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-virtualized.vue:ComboboxVirtualized
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combobox/combobox-virtualized.tsx:Home
  - sveltejs/kit#tests/src/tests/accordion/accordion-multi-test-controlled.svelte:AccordionMultiTestControlled
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/appear.tsx:AppearExample
  - sveltejs/kit#tests/src/tests/accordion/accordion-single-test-controlled.svelte:AccordionSingleTestControlled
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: edd1916d7658
---

# ScrollAreaTest

[← all components](../../README.md) · 62.9 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ScrollAreaTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ScrollAreaTest"]{0.600, 1.000, 0.400, 0.000, 0.538, 1.000, 1.000, 1.000, 0.000, 0.500, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 60%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: type, wrapText, numParagraphs, height, width. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 6 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: type, wrapText, numParagraphs, height, width. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

19 elements, nested 3 deep: 9 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ select
│  ├─ option             name "auto"
│  ├─ option             name "hover"
│  ├─ option             name "scroll"
│  └─ option             name "always"
├─ input
├─ input
├─ input
└─ input
ScrollArea.Root
├─ ScrollArea.Viewport
│  └─ p                  name "Lorem ipsum dolor sit, amet consectetur adipisi…"  ·  when Array(…) is true
├─ ScrollArea.Scrollbar
│  └─ ScrollArea.Thumb
├─ ScrollArea.Scrollbar
│  └─ ScrollArea.Thumb
└─ ScrollArea.Corner
div                      name "outside"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **select** — Interactive, with no accessible name.
- (!) **option** — Responds to pointer input but not to the keyboard.
- (i) **option** — Text written directly into the component, not through translation.
- (!) **option** — Responds to pointer input but not to the keyboard.
- (i) **option** — Text written directly into the component, not through translation.
- (!) **option** — Responds to pointer input but not to the keyboard.
- (i) **option** — Text written directly into the component, not through translation.
- (!) **option** — Responds to pointer input but not to the keyboard.
- (i) **option** — Text written directly into the component, not through translation.
- (!) **input** — Interactive, with no accessible name.
- (!) **input** — Interactive, with no accessible name.
- (!) **input** — Interactive, with no accessible name.
- (!) **input** — Interactive, with no accessible name.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ScrollArea.Corner | `bits-ui` | _not audited_ |
| ScrollArea.Root | `bits-ui` | _not audited_ |
| ScrollArea.Scrollbar | `bits-ui` | _not audited_ |
| ScrollArea.Thumb | `bits-ui` | _not audited_ |
| ScrollArea.Viewport | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ScrollAreaTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScrollAreaTest: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxVirtualized: [0.82, 0.35]
    Home · playground-react: [0.69, 0.26]
    AccordionMultiTestControlled: [0.39, 0.86]
    AppearExample: [0.18, 0.10]
    AccordionSingleTestControlled: [0.17, 0.79]
    Home · playground-react: [0.12, 0.10]
    DocsPager: [0.12, 0.40]
    ComboboxCountries +2 tied: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [ComboboxVirtualized](../tailwindlabs-headlessui/playground-vue-comboboxvirtualized.md) |
| 0.32 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-react-page-examples-combobox-combobox-virtualized-cded9e83-home.md) |
| 0.35 | 1 | [AccordionMultiTestControlled](tests-accordionmultitestcontrolled.md) |
| 0.36 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.36 | 1 | [AccordionSingleTestControlled](tests-accordionsingletestcontrolled.md) |
| 0.37 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.37 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.37 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.38 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.38 | 1 | [DropdownMenuMultipleTest](tests-dropdownmenumultipletest.md) |
| 0.38 | 5 | [DateHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-dateheader.md), [DecadeHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-decadeheader.md), [MonthHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-monthheader.md), [QuarterHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-quarterheader.md), [YearHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-yearheader.md) |
| 0.38 | 1 | [SidebarNavItems](../huntabyte-bits-ui/docs-sidebarnavitems.md) |
| 0.38 | 1 | [ThemeSwitcher](../huntabyte-bits-ui/docs-themeswitcher.md) |
| 0.38 | 1 | [BitsConfigTest](tests-bitsconfigtest.md) |
| 0.38 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.38 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.38 | 1 | [DialogTest](tests-dialogtest.md) |
| 0.38 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.38 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.38 | 1 | [ComboboxTest](tests-comboboxtest.md) |
| 0.38 | 1 | [AlertDialogTest](tests-alertdialogtest.md) |
| 0.39 | 1 | [SidebarNavMainItems](../huntabyte-bits-ui/docs-sidebarnavmainitems.md) |
| 0.39 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.39 | 1 | [ComboboxForceMountTest](tests-comboboxforcemounttest.md) |
| 0.39 | 1 | [SelectTest](tests-selecttest.md) |
| 0.39 | 1 | [SelectForceMountTest](tests-selectforcemounttest.md) |
| 0.39 | 2 | [AlertDialogForceMountTest](tests-alertdialogforcemounttest.md), [DialogForceMountTest](tests-dialogforcemounttest.md) |
| 0.39 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.39 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.39 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.39 | 1 | [TabsTest](tests-tabstest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/scroll-area/scroll-area-test.svelte`
- Read on 2026-12-02
- Fingerprint `edd1916d7658`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
