---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/combinations/tabs-in-dialog.vue:TabsInDialog
name: TabsInDialog
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 62.7
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 1
  composition: 0.75
  dependencies: 0.8639
  documentation: 0
  i18n: 0
  performance: 0.7778
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - small-dependency-tree
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - sveltejs/kit#tests/src/tests/dialog/dialog-shadow-field-test.svelte:DialogShadowFieldTest
  - sveltejs/kit#tests/src/tests/dropdown-menu/dropdown-menu-multiple-test.svelte:DropdownMenuMultipleTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-scroll-container-test.svelte:TooltipScrollContainerTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-trigger-detach-test.svelte:TooltipTriggerDetachTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/context-menu-demo.svelte:ContextMenuDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3c4bfb85c010
---

# TabsInDialog

[← all components](../../README.md) · 62.7 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabsInDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TabsInDialog"]{1.000, 1.000, 0.500, 0.000, 0.000, 0.778, 1.000, 0.864, 0.000, 0.750, 1.000}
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
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 78% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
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
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 7 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

14 elements, nested 6 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button                   name "Open dialog"
Dialog
├─ DialogOverlay
└─ div
   └─ div
      └─ TabGroup
         ├─ TabList
         │  ├─ Tab       name "Tab 1"
         │  ├─ Tab       name "Tab 2"
         │  └─ Tab       name "Tab 3"
         └─ TabPanels
            ├─ TabPanel  name "Panel 1"
            ├─ TabPanel  name "Panel 2"
            └─ TabPanel  name "Panel 3"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **button** — Text written directly into the component, not through translation.
- (i) **Tab** — Text written directly into the component, not through translation.
- (i) **Tab** — Text written directly into the component, not through translation.
- (i) **Tab** — Text written directly into the component, not through translation.
- (i) **TabPanel** — Text written directly into the component, not through translation.
- (i) **TabPanel** — Text written directly into the component, not through translation.
- (i) **TabPanel** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Dialog](headlessui-vue-dialog.md) | `@headlessui/vue` | 73.1 |
| [DialogOverlay](headlessui-vue-dialogoverlay.md) | `@headlessui/vue` | 82.6 |
| [Tab](headlessui-vue-tab.md) | `@headlessui/vue` | 82.8 |
| [TabGroup](headlessui-vue-tabgroup.md) | `@headlessui/vue` | 79.9 |
| [TabList](headlessui-vue-tablist.md) | `@headlessui/vue` | 81.2 |
| [TabPanel](headlessui-vue-tabpanel.md) | `@headlessui/vue` | 83.7 |
| [TabPanels](headlessui-vue-tabpanels.md) | `@headlessui/vue` | 79.5 |

## How it compares

```mermaid
quadrantChart
    title TabsInDialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabsInDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogShadowFieldTest: [0.82, 0.77]
    DropdownMenuMultipleTest: [0.45, 0.90]
    TooltipScrollContainerTest: [0.43, 0.75]
    TooltipTriggerDetachTest: [0.36, 0.75]
    ContextMenuDemo: [0.30, 0.37]
    DropdownMenuDemo: [0.30, 0.37]
    PopoverOverlayTest: [0.22, 0.76]
    Page · repo/ssr-testing: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.28 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.28 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.28 | 1 | [TooltipTriggerDetachTest](../sveltejs-kit/tests-tooltiptriggerdetachtest.md) |
| 0.28 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.28 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.28 | 1 | [PopoverOverlayTest](../sveltejs-kit/tests-popoveroverlaytest.md) |
| 0.29 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.29 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.29 | 1 | [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.29 | 1 | [LinkPreviewTest](../sveltejs-kit/tests-linkpreviewtest.md) |
| 0.29 | 1 | [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.29 | 1 | [TooltipTest](../sveltejs-kit/tests-tooltiptest.md) |
| 0.29 | 1 | [PopoverTest](../sveltejs-kit/tests-popovertest.md) |
| 0.29 | 1 | [TooltipForceMountTest](../sveltejs-kit/tests-tooltipforcemounttest.md) |
| 0.30 | 1 | [RegistrationLifecycleTest](../sveltejs-kit/tests-registrationlifecycletest.md) |
| 0.30 | 1 | [SlideOver](playground-vue-slideover.md) |
| 0.30 | 1 | [LinkPreviewForceMountTest](../sveltejs-kit/tests-linkpreviewforcemounttest.md) |
| 0.30 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.30 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accordion-page-page.md) |
| 0.30 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |
| 0.30 | 2 | [OneSlidePerMove](../leboncoin-spark-web/spark-oneslidepermove.md), [TwoSlidesPerPage](../leboncoin-spark-web/spark-twoslidesperpage.md) |
| 0.30 | 1 | [FocusTrap](playground-vue-focustrap.md) |
| 0.30 | 1 | [AccordionMultiTestControlled](../sveltejs-kit/tests-accordionmultitestcontrolled.md) |
| 0.30 | 1 | [Example](playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.31 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.31 | 1 | [Popover](playground-vue-popover.md) |
| 0.31 | 1 | [Disclosure](playground-vue-disclosure.md) |
| 0.31 | 1 | [Button](playground-vue-button.md) |
| 0.31 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.32 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.32 | 1 | [AlertDialogDemo](../huntabyte-bits-ui/docs-alertdialogdemo.md) |
| 0.32 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.32 | 1 | [PopoverForceMountTest](../sveltejs-kit/tests-popoverforcemounttest.md) |
| 0.32 | 1 | [TooltipTetherTest](../sveltejs-kit/tests-tooltiptethertest.md) |
| 0.32 | 1 | [DialogShadowRootTest](../sveltejs-kit/tests-dialogshadowroottest.md) |
| 0.32 | 2 | [Home · playground-react](playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/combinations/tabs-in-dialog.vue`
- Read on 2026-12-02
- Fingerprint `3c4bfb85c010`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
