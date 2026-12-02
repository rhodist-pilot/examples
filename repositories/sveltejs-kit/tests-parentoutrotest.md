---
component: sveltejs/kit#tests/src/tests/dismissible-layer/parent-outro-test.svelte:ParentOutroTest
name: ParentOutroTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 75.3
dimensions:
  accessibility: 1
  api-design: 0.8333
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - state-coverage
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/dismissible-layer/touch-outside-stop-propagation-test.svelte:TouchOutsideStopPropagationTest
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combinations/tabs-in-dialog.vue:TabsInDialog
  - sveltejs/kit#tests/src/tests/dismissible-layer/registration-lifecycle-test.svelte:RegistrationLifecycleTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-scroll-container-test.svelte:TooltipScrollContainerTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-trigger-teardown-test.svelte:TooltipTriggerTeardownTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 2957c8cab4c1
---

# ParentOutroTest

[← all components](../../README.md) · 75.3 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ParentOutroTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ParentOutroTest"]{1.000, 1.000, 0.833, 0.000, 0.569, 1.000, 1.000, 1.000, 0.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: layer, sideOffset, onInteractOutside, onFocusOutside, onOpenChange. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 10 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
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

21 elements, nested 6 deep: 1 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button                         name "close both"
div                            name "outside"
div                            when shown is true
├─ Popover.Root                when layer is 'popover'
│  ├─ Popover.Trigger          "more"
│  └─ Popover.Content          "body"
├─ Popover.Root                when layer is not 'popover' and layer is 'portalled-popover'
│  ├─ Popover.Trigger          "more"
│  └─ Popover.Portal
│     └─ Popover.Content       "body"
├─ DropdownMenu.Root           when layer is not 'popover' and layer is not 'portalled-popover' and layer is 'menu'
│  ├─ DropdownMenu.Trigger     "more"
│  └─ DropdownMenu.Portal
│     └─ DropdownMenu.Content
│        └─ DropdownMenu.Item  "item"
└─ Select.Root                 when layer is not 'popover' and layer is not 'portalled-popover' and layer is not 'menu'
   ├─ Select.Trigger           "choose"
   └─ Select.Portal
      └─ Select.Content
         └─ Select.Viewport
            └─ Select.Item     "a"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **button** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Popover.Trigger** — Text written directly into the component, not through translation.
- (i) **Popover.Content** — Text written directly into the component, not through translation.
- (i) **Popover.Trigger** — Text written directly into the component, not through translation.
- (i) **Popover.Content** — Text written directly into the component, not through translation.
- (i) **DropdownMenu.Trigger** — Text written directly into the component, not through translation.
- (i) **DropdownMenu.Item** — Text written directly into the component, not through translation.
- (i) **Select.Trigger** — Text written directly into the component, not through translation.
- (i) **Select.Item** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DropdownMenu.Content | `bits-ui` | _not audited_ |
| DropdownMenu.Item | `bits-ui` | _not audited_ |
| DropdownMenu.Portal | `bits-ui` | _not audited_ |
| DropdownMenu.Root | `bits-ui` | _not audited_ |
| DropdownMenu.Trigger | `bits-ui` | _not audited_ |
| [Popover.Content](../leboncoin-spark-web/spark-ui-components-popover-content.md) | `bits-ui` | 79.6 |
| [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) | `bits-ui` | 73.2 |
| Popover.Root | `bits-ui` | _not audited_ |
| [Popover.Trigger](../leboncoin-spark-web/spark-ui-components-popover-trigger.md) | `bits-ui` | 77.3 |
| Select.Content | `bits-ui` | _not audited_ |
| [Select.Item](../leboncoin-spark-web/spark-ui-components-select-item.md) | `bits-ui` | 81.3 |
| Select.Portal | `bits-ui` | _not audited_ |
| Select.Root | `bits-ui` | _not audited_ |
| [Select.Trigger](../leboncoin-spark-web/spark-ui-components-select-trigger.md) | `bits-ui` | 77.5 |
| Select.Viewport | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ParentOutroTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ParentOutroTest: [0.93, 0.50] radius: 8, color: #1a7f37
    TouchOutsideStopPropagationTest: [0.82, 0.46]
    TabsInDialog: [0.65, 0.22]
    RegistrationLifecycleTest: [0.54, 0.49]
    TooltipScrollContainerTest: [0.31, 0.46]
    TooltipTriggerTeardownTest: [0.30, 0.46]
    Home: [0.17, 0.10]
    TooltipTriggerDetachTest: [0.17, 0.46]
    DialogShadowFieldTest: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [TouchOutsideStopPropagationTest](tests-touchoutsidestoppropagationtest.md) |
| 0.37 | 1 | [TabsInDialog](../tailwindlabs-headlessui/playground-vue-tabsindialog.md) |
| 0.38 | 1 | [RegistrationLifecycleTest](tests-registrationlifecycletest.md) |
| 0.40 | 1 | [TooltipScrollContainerTest](tests-tooltipscrollcontainertest.md) |
| 0.40 | 1 | [TooltipTriggerTeardownTest](tests-tooltiptriggerteardowntest.md) |
| 0.41 | 1 | [Home](../huntabyte-bits-ui/docs-home.md) |
| 0.41 | 1 | [TooltipTriggerDetachTest](tests-tooltiptriggerdetachtest.md) |
| 0.42 | 1 | [DialogShadowFieldTest](tests-dialogshadowfieldtest.md) |
| 0.42 | 1 | [AccordionSingleTestControlled](tests-accordionsingletestcontrolled.md) |
| 0.42 | 1 | [AlertDialogDemo](../huntabyte-bits-ui/docs-alertdialogdemo.md) |
| 0.42 | 1 | [OpeningDropdownMenuTest](tests-openingdropdownmenutest.md) |
| 0.42 | 1 | [PopoverOverlayTest](tests-popoveroverlaytest.md) |
| 0.42 | 1 | [PopoverSiblingsTest](tests-popoversiblingstest.md) |
| 0.42 | 1 | [DialogShadowRootTest](tests-dialogshadowroottest.md) |
| 0.42 | 1 | [SsrIdsTest](../huntabyte-bits-ui/bits-ui-ssridstest.md) |
| 0.43 | 1 | [MenubarDemo](../huntabyte-bits-ui/docs-menubardemo.md) |
| 0.43 | 1 | [PopoverTest](tests-popovertest.md) |
| 0.43 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.43 | 1 | [TooltipForceMountTest](tests-tooltipforcemounttest.md) |
| 0.43 | 1 | [BitsConfigDirectionTest](tests-bitsconfigdirectiontest.md) |
| 0.43 | 1 | [Avatar](../leboncoin-spark-ios/sparkcomponentavatar-avatar.md) |
| 0.43 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.43 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.43 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.43 | 1 | [DialogDemoNested](../huntabyte-bits-ui/docs-dialogdemonested.md) |
| 0.43 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.43 | 1 | [TooltipTest](tests-tooltiptest.md) |
| 0.43 | 3 | [RadioGroupDemo](../huntabyte-bits-ui/docs-radiogroupdemo.md), [RadioGroupDemoDisabled](../huntabyte-bits-ui/docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](../huntabyte-bits-ui/docs-radiogroupdemoreadonly.md) |
| 0.43 | 1 | [LinkPreviewForceMountTest](tests-linkpreviewforcemounttest.md) |
| 0.43 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.43 | 1 | [LinkPreviewTest](tests-linkpreviewtest.md) |
| 0.43 | 1 | [CollapsibleReplacementTest](tests-collapsiblereplacementtest.md) |
| 0.43 | 1 | [AccordionMultiTestControlled](tests-accordionmultitestcontrolled.md) |
| 0.43 | 1 | [AccordionNestedTest](tests-accordionnestedtest.md) |
| 0.43 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.44 | 1 | [FocusScopeScrollTest](tests-focusscopescrolltest.md) |
| 0.44 | 1 | [DialogTooltipTest](tests-dialogtooltiptest.md) |
| 0.44 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/dismissible-layer/parent-outro-test.svelte`
- Read on 2026-12-02
- Fingerprint `2957c8cab4c1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
