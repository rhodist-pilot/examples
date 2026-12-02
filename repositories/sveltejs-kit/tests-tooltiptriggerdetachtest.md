---
component: sveltejs/kit#tests/src/tests/tooltip/tooltip-trigger-detach-test.svelte:TooltipTriggerDetachTest
name: TooltipTriggerDetachTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 73.34
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: null
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - state-coverage
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/dialog/dialog-shadow-root-test.svelte:DialogShadowRootTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-trigger-teardown-test.svelte:TooltipTriggerTeardownTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-scroll-container-test.svelte:TooltipScrollContainerTest
  - sveltejs/kit#tests/src/tests/collapsible/collapsible-replacement-test.svelte:CollapsibleReplacementTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-singleton-controlled-test.svelte:TooltipSingletonControlledTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c0f40bff6741
---

# TooltipTriggerDetachTest

[← all components](../../README.md) · 73.3 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TooltipTriggerDetachTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TooltipTriggerDetachTest"]{1.000, 1.000, 0.500, 0.000, 0.800, 1.000, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 5 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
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

11 elements, nested 3 deep: 5 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Tooltip.Provider
├─ div
│  └─ Tooltip.Trigger
└─ Tooltip.Root
button                 name "toggle"
button                 name "rename"
button                 name "open a"
button                 name "open b"
button                 name "close"
div                    text from computed
div                    text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **button** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Tooltip.Provider | `bits-ui` | _not audited_ |
| Tooltip.Root | `bits-ui` | _not audited_ |
| Tooltip.Trigger | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TooltipTriggerDetachTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TooltipTriggerDetachTest: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogShadowRootTest: [0.82, 0.58]
    TooltipTriggerTeardownTest: [0.64, 0.50]
    TooltipScrollContainerTest: [0.45, 0.50]
    CollapsibleReplacementTest: [0.41, 0.41]
    TooltipSingletonControlledTest: [0.33, 0.50]
    TooltipDemoControlledTriggerId: [0.28, 0.21]
    TooltipSingletonEdgeTest: [0.25, 0.50]
    App · playground-react: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [DialogShadowRootTest](tests-dialogshadowroottest.md) |
| 0.20 | 1 | [TooltipTriggerTeardownTest](tests-tooltiptriggerteardowntest.md) |
| 0.21 | 1 | [TooltipScrollContainerTest](tests-tooltipscrollcontainertest.md) |
| 0.21 | 1 | [CollapsibleReplacementTest](tests-collapsiblereplacementtest.md) |
| 0.21 | 1 | [TooltipSingletonControlledTest](tests-tooltipsingletoncontrolledtest.md) |
| 0.21 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.21 | 1 | [TooltipSingletonEdgeTest](tests-tooltipsingletonedgetest.md) |
| 0.22 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.22 | 1 | [TooltipTetherTest](tests-tooltiptethertest.md) |
| 0.23 | 2 | [OneSlidePerMove](../leboncoin-spark-web/spark-oneslidepermove.md), [TwoSlidesPerPage](../leboncoin-spark-web/spark-twoslidesperpage.md) |
| 0.23 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.23 | 1 | [DialogShadowFieldTest](tests-dialogshadowfieldtest.md) |
| 0.24 | 1 | [TouchOutsideStopPropagationTest](tests-touchoutsidestoppropagationtest.md) |
| 0.25 | 1 | [AccordionSingleTestControlled](tests-accordionsingletestcontrolled.md) |
| 0.25 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md) |
| 0.25 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.25 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.25 | 1 | [DropdownMenuMultipleTest](tests-dropdownmenumultipletest.md) |
| 0.26 | 1 | [RegistrationLifecycleTest](tests-registrationlifecycletest.md) |
| 0.26 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.26 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.26 | 1 | [LinkPreviewTest](tests-linkpreviewtest.md) |
| 0.27 | 1 | [AccordionMultiTestControlled](tests-accordionmultitestcontrolled.md) |
| 0.27 | 1 | [PopoverOverlayTest](tests-popoveroverlaytest.md) |
| 0.27 | 1 | [FocusScopeScrollTest](tests-focusscopescrolltest.md) |
| 0.27 | 1 | [LinkPreviewForceMountTest](tests-linkpreviewforcemounttest.md) |
| 0.28 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accordion-page-page.md) |
| 0.28 | 1 | [PanelPicker](../ant-design-ant-design/antd-panelpicker.md) |
| 0.28 | 1 | [PopoverTest](tests-popovertest.md) |
| 0.28 | 1 | [TooltipForceMountTest](tests-tooltipforcemounttest.md) |
| 0.28 | 1 | [TabsInDialog](../tailwindlabs-headlessui/playground-vue-tabsindialog.md) |
| 0.28 | 1 | [TooltipTest](tests-tooltiptest.md) |
| 0.28 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.28 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.28 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.28 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.28 | 2 | [RadioGroupDemo](../huntabyte-bits-ui/docs-radiogroupdemo.md), [RadioGroupDemoDisabled](../huntabyte-bits-ui/docs-radiogroupdemodisabled.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/tooltip/tooltip-trigger-detach-test.svelte`
- Read on 2026-12-02
- Fingerprint `c0f40bff6741`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
