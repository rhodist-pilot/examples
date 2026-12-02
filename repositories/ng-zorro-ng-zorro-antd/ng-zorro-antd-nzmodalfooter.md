---
component: NG-ZORRO/ng-zorro-antd#components/modal/modal-footer.component.ts:NzModalFooter
name: NzModalFooter
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 79.05
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.4742
  resilience: 0.4
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/focus-trap/focus-trap.vue:FocusTrap
  - tusen-ai/naive-ui#src/carousel/src/CarouselArrow.tsx:CarouselArrow
  - NG-ZORRO/ng-zorro-antd#components/popconfirm/popconfirm.ts:NzPopconfirm
  - sveltejs/kit#tests/src/tests/accordion/accordion-multi-test-controlled.svelte:AccordionMultiTestControlled
  - tailwindlabs/headlessui#playgrounds/vue/src/components/popover/popover.vue:Popover
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e53abd95de5a
---

# NzModalFooter

[← all components](../../README.md) · 79.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzModalFooter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzModalFooter"]{1.000, 1.000, 1.000, 0.000, 0.769, 0.474, 0.938, 1.000, 0.800, 0.400, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 2 of 5 | 47%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modalRef, onCancelTriggered, onOkTriggered. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 133107 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Compressed bundle size | Performance | 45% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 21587 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 3 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ button  text from prop  ·  when buttons is true
├─ div     when buttons is false
├─ button  text from prop  ·  when config.nzCancelText is provided
└─ button  text from prop  ·  when config.nzOkText is provided
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzModalFooter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzModalFooter: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusTrap: [0.82, 0.22]
    CarouselArrow: [0.77, 0.13]
    NzPopconfirm: [0.67, 0.27]
    AccordionMultiTestControlled: [0.38, 0.34]
    Popover: [0.36, 0.10]
    Searchbar: [0.28, 0.19]
    DateHeader +4 tied: [0.22, 0.35]
    NzSplitter: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.41 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.41 | 1 | [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) |
| 0.42 | 1 | [AccordionMultiTestControlled](../sveltejs-kit/tests-accordionmultitestcontrolled.md) |
| 0.42 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.43 | 1 | [Searchbar](ng-zorro-antd-searchbar.md) |
| 0.43 | 5 | [DateHeader](ng-zorro-antd-dateheader.md), [DecadeHeader](ng-zorro-antd-decadeheader.md), [MonthHeader](ng-zorro-antd-monthheader.md), [QuarterHeader](ng-zorro-antd-quarterheader.md), [YearHeader](ng-zorro-antd-yearheader.md) |
| 0.43 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.44 | 1 | [RatingGroupTest](../sveltejs-kit/tests-ratinggrouptest.md) |
| 0.44 | 1 | [NzRateItem](ng-zorro-antd-nzrateitem.md) |
| 0.44 | 1 | [FixedWidgets](ng-zorro-antd-fixedwidgets.md) |
| 0.44 | 1 | [AccordionSingleTestControlled](../sveltejs-kit/tests-accordionsingletestcontrolled.md) |
| 0.44 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.44 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.44 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.44 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.44 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.44 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.44 | 1 | [Radio](../ant-design-ant-design/antd-radio.md) |
| 0.44 | 1 | [PanelPicker](../ant-design-ant-design/antd-panelpicker.md) |
| 0.45 | 1 | [NzAffix](ng-zorro-antd-nzaffix.md) |
| 0.45 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.45 | 1 | [ThemeSwitcher](../huntabyte-bits-ui/docs-themeswitcher.md) |
| 0.45 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.45 | 1 | [PinInputTest](../sveltejs-kit/tests-pininputtest.md) |
| 0.45 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.45 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.45 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.45 | 1 | [NzModalTitle](ng-zorro-antd-nzmodaltitle.md) |
| 0.45 | 1 | [Scrim](../leboncoin-spark-android/spark-catalog-scrim.md) |
| 0.45 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.45 | 1 | [DialogShadowRootTest](../sveltejs-kit/tests-dialogshadowroottest.md) |
| 0.45 | 1 | [CalendarTest](../sveltejs-kit/tests-calendartest.md) |
| 0.45 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.45 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.45 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/modal/modal-footer.component.ts`
- Read on 2026-12-02
- Fingerprint `e53abd95de5a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
