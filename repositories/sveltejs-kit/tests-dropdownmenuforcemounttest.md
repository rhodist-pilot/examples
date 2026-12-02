---
component: sveltejs/kit#tests/src/tests/dropdown-menu/dropdown-menu-force-mount-test.svelte:DropdownMenuForceMountTest
name: DropdownMenuForceMountTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 75.62
dimensions:
  accessibility: 1
  api-design: 0.4
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - state-coverage
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/context-menu/context-menu-force-mount-test.svelte:ContextMenuForceMountTest
  - sveltejs/kit#tests/src/tests/context-menu/context-menu-test.svelte:ContextMenuTest
  - sveltejs/kit#tests/src/tests/navigation-menu/navigation-menu-test.svelte:NavigationMenuTest
  - sveltejs/kit#tests/src/tests/dropdown-menu/dropdown-menu-test.svelte:DropdownMenuTest
  - sveltejs/kit#tests/src/tests/dialog/dialog-test.svelte:DialogTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 864d2849c67f
---

# DropdownMenuForceMountTest

[← all components](../../README.md) · 75.6 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DropdownMenuForceMountTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DropdownMenuForceMountTest"]{1.000, 1.000, 0.400, 0.000, 0.800, 1.000, 1.000, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: checked, subChecked, radio, subRadio, open, contentProps, portalProps, withOpenCheck. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 4 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: checked, subChecked, radio, subRadio, open, contentProps, portalProps, withOpenCheck. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

16 elements, nested 5 deep: 7 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
main
├─ div                            name "outside"
├─ button                         name "previous button"
├─ div
│  └─ DropdownMenu.Root
│     ├─ DropdownMenu.Trigger     "open"
│     └─ DropdownMenu.Portal
│        ├─ DropdownMenu.Content  when withOpenCheck is true
│        └─ DropdownMenu.Content  when withOpenCheck is false
├─ button                         name "next button"
├─ button                         text from computed
├─ button                         text from computed
├─ button                         text from computed
├─ button                         name "radio-main"  ·  text from computed  ·  aria-label="radio-main"
├─ button                         name "radio-sub"  ·  text from computed  ·  aria-label="radio-sub"
└─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **div** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.
- (i) **DropdownMenu.Trigger** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DropdownMenu.Content | `bits-ui` | _not audited_ |
| DropdownMenu.Portal | `bits-ui` | _not audited_ |
| DropdownMenu.Root | `bits-ui` | _not audited_ |
| DropdownMenu.Trigger | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ContextMenuForceMountTest](tests-contextmenuforcemounttest.md) | identical |

## How it compares

```mermaid
quadrantChart
    title DropdownMenuForceMountTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DropdownMenuForceMountTest +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuTest: [0.82, 0.46]
    NavigationMenuTest: [0.78, 0.24]
    DropdownMenuTest: [0.76, 0.45]
    DialogTest: [0.69, 0.52]
    AlertDialogTest: [0.53, 0.52]
    AlertDialogForceMountTest +1 tied: [0.29, 0.52]
    PinInputTest: [0.28, 0.30]
    ComboboxTest: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [ContextMenuForceMountTest](tests-contextmenuforcemounttest.md) |
| 0.18 | 1 | [ContextMenuTest](tests-contextmenutest.md) |
| 0.18 | 1 | [NavigationMenuTest](tests-navigationmenutest.md) |
| 0.18 | 1 | [DropdownMenuTest](tests-dropdownmenutest.md) |
| 0.18 | 1 | [DialogTest](tests-dialogtest.md) |
| 0.19 | 1 | [AlertDialogTest](tests-alertdialogtest.md) |
| 0.21 | 2 | [AlertDialogForceMountTest](tests-alertdialogforcemounttest.md), [DialogForceMountTest](tests-dialogforcemounttest.md) |
| 0.21 | 1 | [PinInputTest](tests-pininputtest.md) |
| 0.22 | 1 | [ComboboxTest](tests-comboboxtest.md) |
| 0.23 | 1 | [TooltipTest](tests-tooltiptest.md) |
| 0.23 | 1 | [ComboboxForceMountTest](tests-comboboxforcemounttest.md) |
| 0.24 | 1 | [PopoverTest](tests-popovertest.md) |
| 0.24 | 1 | [TooltipTetherTest](tests-tooltiptethertest.md) |
| 0.24 | 1 | [SelectTest](tests-selecttest.md) |
| 0.24 | 1 | [TooltipSingletonControlledTest](tests-tooltipsingletoncontrolledtest.md) |
| 0.24 | 1 | [DateRangePickerTest](tests-daterangepickertest.md) |
| 0.25 | 1 | [TooltipSingletonEdgeTest](tests-tooltipsingletonedgetest.md) |
| 0.25 | 1 | [SelectForceMountTest](tests-selectforcemounttest.md) |
| 0.25 | 1 | [PopoverOverlayTest](tests-popoveroverlaytest.md) |
| 0.25 | 1 | [DatePickerTest](tests-datepickertest.md) |
| 0.25 | 1 | [PopoverHoverTest](tests-popoverhovertest.md) |
| 0.25 | 1 | [LinkPreviewForceMountTest](tests-linkpreviewforcemounttest.md) |
| 0.25 | 1 | [RatingGroupTest](tests-ratinggrouptest.md) |
| 0.26 | 1 | [TooltipForceMountTest](tests-tooltipforcemounttest.md) |
| 0.26 | 1 | [ToolbarTest](tests-toolbartest.md) |
| 0.26 | 1 | [LinkPreviewTest](tests-linkpreviewtest.md) |
| 0.26 | 1 | [CollapsibleHiddenUntilFoundTest](tests-collapsiblehiddenuntilfoundtest.md) |
| 0.27 | 1 | [CalendarTest](tests-calendartest.md) |
| 0.27 | 1 | [PopoverForceMountTest](tests-popoverforcemounttest.md) |
| 0.28 | 1 | [SelectMultiTest](tests-selectmultitest.md) |
| 0.28 | 1 | [TabsTest](tests-tabstest.md) |
| 0.28 | 1 | [ComboboxMultiTest](tests-comboboxmultitest.md) |
| 0.28 | 1 | [SelectValueLabelPersistTest](tests-selectvaluelabelpersisttest.md) |
| 0.28 | 2 | [ComboboxTriggerInputTest](tests-comboboxtriggerinputtest.md), [SelectChildTriggerTest](tests-selectchildtriggertest.md) |
| 0.29 | 1 | [CollapsibleForceMountTest](tests-collapsibleforcemounttest.md) |
| 0.29 | 1 | [MenubarTest](tests-menubartest.md) |
| 0.30 | 1 | [ToggleTest](tests-toggletest.md) |
| 0.30 | 1 | [FocusScopeScrollTest](tests-focusscopescrolltest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/dropdown-menu/dropdown-menu-force-mount-test.svelte`
- Read on 2026-12-02
- Fingerprint `864d2849c67f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
