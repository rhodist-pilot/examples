---
component: rhodist-pilot/primitives#apps/ssr-testing/app/primitive-merge/page.tsx:Page
name: Page
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 53.7
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 0.5
  documentation: 0
  i18n: 0.8
  performance: 0.8571
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - no-known-vulnerabilities
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxSelectedItems.tsx:Combobox.SelectedItems
  - huntabyte/bits-ui#docs/src/lib/components/demos/date-picker-demo.svelte:DatePickerDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/date-field-demo.svelte:DateFieldDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/time-field-demo.svelte:TimeFieldDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/combobox-demo-transition.svelte:ComboboxDemoTransition
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e59e898e5396
---

# Page

[← all components](../../README.md) · 53.7 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Page"]{1.000, 0.500, 0.000, 0.000, 0.857, 1.000, 0.500, 0.800, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Providers
└─ div               text from i18n
   └─ PrimitiveNode  for each item
      └─ Child
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [PrimitiveNode](repo-ssr-testing-primitivenode.md) | `./primitive-node` | 53.6 |
| [Providers](repo-ssr-testing-providers.md) | `./providers` | 54.4 |

## How it compares

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Page · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.SelectedItems: [0.82, 0.85]
    DatePickerDemo: [0.63, 0.51]
    DateFieldDemo +1 tied: [0.58, 0.53]
    ComboboxDemoTransition: [0.51, 0.51]
    SliderInAccordionTest: [0.50, 0.79]
    AntdProvider +1 tied: [0.29, 0.90]
    Group: [0.08, 0.86]
    DateRangeFieldDemo +1 tied: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [Combobox.SelectedItems](../leboncoin-spark-web/spark-ui-components-combobox-selecteditems.md) |
| 0.18 | 1 | [DatePickerDemo](../huntabyte-bits-ui/docs-datepickerdemo.md) |
| 0.18 | 2 | [DateFieldDemo](../huntabyte-bits-ui/docs-datefielddemo.md), [TimeFieldDemo](../huntabyte-bits-ui/docs-timefielddemo.md) |
| 0.18 | 1 | [ComboboxDemoTransition](../huntabyte-bits-ui/docs-comboboxdemotransition.md) |
| 0.18 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.19 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](../leboncoin-spark-web/spark-ui-components-ratingdisplayprovider.md) |
| 0.20 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.20 | 2 | [DateRangeFieldDemo](../huntabyte-bits-ui/docs-daterangefielddemo.md), [TimeRangeFieldDemo](../huntabyte-bits-ui/docs-timerangefielddemo.md) |
| 0.20 | 1 | [DateRangePickerDemo](../huntabyte-bits-ui/docs-daterangepickerdemo.md) |
| 0.20 | 1 | [AccordionDemoHorizontalCards](../huntabyte-bits-ui/docs-accordiondemohorizontalcards.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-hover-card-page-page.md) |
| 0.21 | 1 | [AdaptativeStackIllustrationView](../leboncoin-spark-ios/sparkdemo-adaptativestackillustrationview.md) |
| 0.21 | 1 | [Item](../framer-motion/framer-motion-item.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-tooltip-page-page.md) |
| 0.21 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.21 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-form-page-page.md) |
| 0.21 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.22 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.22 | 2 | [ContextMenuDemoTransition](../huntabyte-bits-ui/docs-contextmenudemotransition.md), [TooltipDemo](../huntabyte-bits-ui/docs-tooltipdemo.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |
| 0.22 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.22 | 1 | [SelectDemoCustomAnchor](../huntabyte-bits-ui/docs-selectdemocustomanchor.md) |
| 0.22 | 1 | [AvatarDemo](../huntabyte-bits-ui/docs-avatardemo.md) |
| 0.22 | 1 | [LinkPreviewDemoTransition](../huntabyte-bits-ui/docs-linkpreviewdemotransition.md) |
| 0.22 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.22 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.22 | 1 | [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) |
| 0.22 | 1 | [LightSwitch](../huntabyte-bits-ui/docs-lightswitch.md) |
| 0.22 | 1 | [TextareaGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-leadingicon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/primitive-merge/page.tsx`
- Read on 2026-12-02
- Fingerprint `e59e898e5396`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
