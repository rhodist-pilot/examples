---
component: NG-ZORRO/ng-zorro-antd#components/date-picker/lib/quarter-header.component.ts:QuarterHeader
name: QuarterHeader
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 73.17
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.8062
  resilience: 0
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - interaction-tests
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/date-picker/lib/date-header.component.ts:DateHeader
  - NG-ZORRO/ng-zorro-antd#components/date-picker/lib/decade-header.component.ts:DecadeHeader
  - NG-ZORRO/ng-zorro-antd#components/date-picker/lib/month-header.component.ts:MonthHeader
  - NG-ZORRO/ng-zorro-antd#components/date-picker/lib/year-header.component.ts:YearHeader
  - tusen-ai/naive-ui#src/carousel/src/CarouselArrow.tsx:CarouselArrow
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 55ad1b9bb542
---

# QuarterHeader

[← all components](../../README.md) · 73.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title QuarterHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["QuarterHeader"]{1.000, 1.000, 1.000, 0.000, 0.308, 0.806, 0.938, 1.000, 0.800, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 81% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 3 deep: 5 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ button     role="button"
│  └─ span
├─ button     role="button"
│  └─ span
├─ div
│  └─ button  text from prop  ·  role="button"
├─ button     role="button"
│  └─ span
└─ button     role="button"
   └─ span
```

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 4 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [DateHeader](ng-zorro-antd-dateheader.md) | identical |
| [DecadeHeader](ng-zorro-antd-decadeheader.md) | identical |
| [MonthHeader](ng-zorro-antd-monthheader.md) | identical |
| [YearHeader](ng-zorro-antd-yearheader.md) | identical |

## How it compares

```mermaid
quadrantChart
    title QuarterHeader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    QuarterHeader +4 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    CarouselArrow: [0.82, 0.27]
    FocusTrap: [0.49, 0.36]
    ThemeSwitcher: [0.38, 0.25]
    ConditionalPortal: [0.23, 0.21]
    SimpleTabs: [0.22, 0.31]
    Home · playground-react: [0.20, 0.10]
    Popover: [0.18, 0.23]
    MicroAnimationContentUIView: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 4 | [DateHeader](ng-zorro-antd-dateheader.md), [DecadeHeader](ng-zorro-antd-decadeheader.md), [MonthHeader](ng-zorro-antd-monthheader.md), [YearHeader](ng-zorro-antd-yearheader.md) |
| 0.23 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.26 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.27 | 1 | [ThemeSwitcher](../huntabyte-bits-ui/docs-themeswitcher.md) |
| 0.28 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.28 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.28 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.29 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.29 | 1 | [AccordionMultiTestControlled](../sveltejs-kit/tests-accordionmultitestcontrolled.md) |
| 0.30 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.30 | 1 | [RadioGroupTest](../sveltejs-kit/tests-radiogrouptest.md) |
| 0.30 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.30 | 1 | [Example · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.30 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.30 | 1 | [Example · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.30 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.30 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.30 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.31 | 1 | [CalendarDemoPresets](../huntabyte-bits-ui/docs-calendardemopresets.md) |
| 0.31 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.31 | 1 | [SidebarNavMainItems](../huntabyte-bits-ui/docs-sidebarnavmainitems.md) |
| 0.31 | 1 | [SidebarNavItems](../huntabyte-bits-ui/docs-sidebarnavitems.md) |
| 0.31 | 1 | [AccordionSingleTestControlled](../sveltejs-kit/tests-accordionsingletestcontrolled.md) |
| 0.31 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.31 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.31 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.31 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.32 | 1 | [RatingGroupTest](../sveltejs-kit/tests-ratinggrouptest.md) |
| 0.32 | 1 | [PinInputTest](../sveltejs-kit/tests-pininputtest.md) |
| 0.32 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.32 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-popover-popover-home.md) |
| 0.32 | 1 | [TabsTest](../sveltejs-kit/tests-tabstest.md) |
| 0.32 | 1 | [RatingGroupDemoNoHover](../huntabyte-bits-ui/docs-ratinggroupdemonohover.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/date-picker/lib/quarter-header.component.ts`
- Read on 2026-12-02
- Fingerprint `55ad1b9bb542`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
