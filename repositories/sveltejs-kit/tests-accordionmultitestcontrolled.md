---
component: sveltejs/kit#tests/src/tests/accordion/accordion-multi-test-controlled.svelte:AccordionMultiTestControlled
name: AccordionMultiTestControlled
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 73.04
dimensions:
  accessibility: 1
  api-design: 0.4
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - input-documentation
  - pluralization
  - state-coverage
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/accordion/accordion-single-test-controlled.svelte:AccordionSingleTestControlled
  - sveltejs/kit#tests/src/tests/dropdown-menu/dropdown-menu-scroll-padding-test.svelte:DropdownMenuScrollPaddingTest
  - sveltejs/kit#tests/src/tests/combobox/combobox-page-scroll-test.svelte:ComboboxPageScrollTest
  - sveltejs/kit#tests/src/tests/dialog/dialog-shadow-field-test.svelte:DialogShadowFieldTest
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/prop-copy.svelte:PropCopy
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f73b64d08910
---

# AccordionMultiTestControlled

[← all components](../../README.md) · 73.0 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AccordionMultiTestControlled
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AccordionMultiTestControlled"]{1.000, 1.000, 0.400, 0.000, 0.800, 1.000, 1.000, 1.000, 0.000, 0.500, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, items, value. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: disabled, items, value. |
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

7 elements, nested 4 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                         text from computed
button                      name "Update Value"
Accordion.Root
└─ Accordion.Item           when items is true
   ├─ Accordion.Header
   │  └─ Accordion.Trigger  text from computed
   └─ Accordion.Content     text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Accordion.Content | `bits-ui` | _not audited_ |
| Accordion.Header | `bits-ui` | _not audited_ |
| [Accordion.Item](../leboncoin-spark-web/spark-ui-components-accordion-item.md) | `bits-ui` | 81.5 |
| Accordion.Root | `bits-ui` | _not audited_ |
| Accordion.Trigger | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title AccordionMultiTestControlled
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AccordionMultiTestControlled: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionSingleTestControlled: [0.82, 0.46]
    DropdownMenuScrollPaddingTest: [0.28, 0.40]
    ComboboxPageScrollTest: [0.21, 0.35]
    DialogShadowFieldTest: [0.21, 0.52]
    PropCopy: [0.17, 0.32]
    NzNotificationContainer: [0.13, 0.32]
    SliderDemoCustomSteps: [0.12, 0.10]
    ContextMenuRapidTest: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [AccordionSingleTestControlled](tests-accordionsingletestcontrolled.md) |
| 0.21 | 1 | [DropdownMenuScrollPaddingTest](tests-dropdownmenuscrollpaddingtest.md) |
| 0.22 | 1 | [ComboboxPageScrollTest](tests-comboboxpagescrolltest.md) |
| 0.22 | 1 | [DialogShadowFieldTest](tests-dialogshadowfieldtest.md) |
| 0.23 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.23 | 1 | [NzNotificationContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nznotificationcontainer.md) |
| 0.23 | 1 | [SliderDemoCustomSteps](../huntabyte-bits-ui/docs-sliderdemocustomsteps.md) |
| 0.24 | 1 | [ContextMenuRapidTest](tests-contextmenurapidtest.md) |
| 0.24 | 1 | [SelectTest](tests-selecttest.md) |
| 0.25 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.25 | 1 | [SelectForceMountTest](tests-selectforcemounttest.md) |
| 0.25 | 1 | [TooltipTriggerTeardownTest](tests-tooltiptriggerteardowntest.md) |
| 0.25 | 1 | [LinkPreviewTest](tests-linkpreviewtest.md) |
| 0.25 | 1 | [LinkPreviewForceMountTest](tests-linkpreviewforcemounttest.md) |
| 0.25 | 1 | [DropdownMenuMultipleTest](tests-dropdownmenumultipletest.md) |
| 0.25 | 1 | [TooltipScrollContainerTest](tests-tooltipscrollcontainertest.md) |
| 0.25 | 1 | [PopoverOverlayTest](tests-popoveroverlaytest.md) |
| 0.26 | 1 | [PopoverTest](tests-popovertest.md) |
| 0.26 | 1 | [TooltipForceMountTest](tests-tooltipforcemounttest.md) |
| 0.26 | 1 | [ThemeSwitcher](../huntabyte-bits-ui/docs-themeswitcher.md) |
| 0.26 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.26 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.26 | 1 | [TooltipTest](tests-tooltiptest.md) |
| 0.26 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.26 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.26 | 4 | [SliderDemoMultiple](../huntabyte-bits-ui/docs-sliderdemomultiple.md), [SliderDemoThumbLabels](../huntabyte-bits-ui/docs-sliderdemothumblabels.md), [SliderDemoTickLabels](../huntabyte-bits-ui/docs-sliderdemoticklabels.md), [SliderDemoTicks](../huntabyte-bits-ui/docs-sliderdemoticks.md) |
| 0.26 | 1 | [ComboboxForceMountTest](tests-comboboxforcemounttest.md) |
| 0.26 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.27 | 1 | [ComboboxTest](tests-comboboxtest.md) |
| 0.27 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.27 | 1 | [PortalTest](tests-portaltest.md) |
| 0.27 | 1 | [CalendarDemoPresets](../huntabyte-bits-ui/docs-calendardemopresets.md) |
| 0.27 | 1 | [CollapsibleReplacementTest](tests-collapsiblereplacementtest.md) |
| 0.27 | 2 | [AccordionMultiTest](tests-accordionmultitest.md), [AccordionSingleTest](tests-accordionsingletest.md) |
| 0.27 | 1 | [TooltipTriggerDetachTest](tests-tooltiptriggerdetachtest.md) |
| 0.27 | 1 | [BitsConfigDirInheritTest](tests-bitsconfigdirinherittest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/accordion/accordion-multi-test-controlled.svelte`
- Read on 2026-12-02
- Fingerprint `f73b64d08910`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
