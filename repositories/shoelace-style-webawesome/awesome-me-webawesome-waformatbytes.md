---
component: shoelace-style/webawesome#packages/webawesome/src/components/format-bytes/format-bytes.ts:WaFormatBytes
name: WaFormatBytes
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 69.89
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.2857
  i18n: 0
  performance: 0.1667
  resilience: 1
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - locale-aware-formatting
  - no-known-vulnerabilities
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/format-number/format-number.ts:WaFormatNumber
  - sveltejs/kit#tests/src/tests/calendar/calendar-spread-props-test.svelte:CalendarSpreadPropsTest
  - acme/design-system#feature-lit-base-class/src/internal/acme-element.ts:AcmeElement
  - acme/design-system#feature-lit-base-class/src/internal/form-element.ts:AcmeFormElement
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/dialog-with-shadow-children.tsx:MyCustomElement
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 6bf584d00131
---

# WaFormatBytes

[← all components](../../README.md) · 69.9 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaFormatBytes
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaFormatBytes"]{1.000, 1.000, 0.286, 0.440, 0.167, 0.917, 0.500, 0.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 11 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 2 · 1 could not be checked | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility), Composed content (Composition & Integration).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaFormatBytes
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaFormatBytes: [0.93, 0.50] radius: 8, color: #1a7f37
    WaFormatNumber: [0.82, 0.59]
    CalendarSpreadPropsTest: [0.37, 0.74]
    AcmeElement: [0.28, 0.61]
    AcmeFormElement: [0.28, 0.66]
    MyCustomElement: [0.23, 0.20]
    RenderSorter: [0.16, 0.33]
    RatingSimpleLarge: [0.11, 0.90]
    RatingSimple: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [WaFormatNumber](awesome-me-webawesome-waformatnumber.md) |
| 0.19 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |
| 0.20 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.20 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.20 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.21 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.22 | 1 | [RatingSimpleLarge](../leboncoin-spark-android/spark-ratingsimplelarge.md) |
| 0.22 | 1 | [RatingSimple](../leboncoin-spark-android/spark-ratingsimple.md) |
| 0.22 | 1 | [WaSkeleton](awesome-me-webawesome-waskeleton.md) |
| 0.22 | 1 | [MenuMask](../tusen-ai-naive-ui/naive-ui-menumask.md) |
| 0.22 | 1 | [WaRelativeTime](awesome-me-webawesome-warelativetime.md) |
| 0.22 | 1 | [RenderFilter](../tusen-ai-naive-ui/naive-ui-renderfilter.md) |
| 0.22 | 2 | [SelectGroupHeader](../tusen-ai-naive-ui/naive-ui-selectgroupheader.md), [SelectOption](../tusen-ai-naive-ui/naive-ui-selectoption.md) |
| 0.23 | 1 | [DropdownGroupHeader](../tusen-ai-naive-ui/naive-ui-dropdowngroupheader.md) |
| 0.23 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.23 | 4 | [MockList](../react-component-virtual-list/rc-component-virtual-list-mocklist.md), [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.23 | 1 | [DescriptionsItem](../tusen-ai-naive-ui/naive-ui-descriptionsitem.md) |
| 0.23 | 1 | [NModalProvider](../tusen-ai-naive-ui/naive-ui-nmodalprovider.md) |
| 0.23 | 1 | [NzImageGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimagegroup.md) |
| 0.24 | 2 | [IconSwitchTransition](../tusen-ai-naive-ui/naive-ui-iconswitchtransition.md), [Wrapper](../tusen-ai-naive-ui/naive-ui-wrapper.md) |
| 0.24 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.24 | 1 | [ComponentAnatomy](awesome-me-webawesome-componentanatomy.md) |
| 0.24 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.24 | 1 | [NDialogProvider](../tusen-ai-naive-ui/naive-ui-ndialogprovider.md) |
| 0.24 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.24 | 1 | [ScrollLock](../huntabyte-bits-ui/bits-ui-scrolllock.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/format-bytes/format-bytes.ts`
- Read on 2026-12-02
- Fingerprint `6bf584d00131`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
