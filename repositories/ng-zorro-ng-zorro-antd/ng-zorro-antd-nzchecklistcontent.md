---
component: NG-ZORRO/ng-zorro-antd#components/check-list/check-list-content.component.ts:NzCheckListContent
name: NzCheckListContent
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 70.93
dimensions:
  accessibility: 0.7692
  api-design: 1
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.7857
  performance: 0.5952
  resilience: 0.5
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - interaction-tests
  - keyboard-operability
  - pluralization
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/hash-code/hash-code.component.ts:NzHashCode
  - NG-ZORRO/ng-zorro-antd#components/upload/upload-list.component.ts:NzUploadList
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter.component.ts:NzTableFilter
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-item.component.ts:NzPaginationItem
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 45a1773de443
---

# NzCheckListContent

[← all components](../../README.md) · 70.9 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCheckListContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzCheckListContent"]{0.769, 1.000, 1.000, 0.000, 0.308, 0.595, 0.917, 1.000, 0.786, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 4 | 77%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 79% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: locale, items, index, progress, title, footer, onClosePopover, onHide. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 103993 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

28 elements, nested 6 deep: 6 interactive, 9 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-check-list-content
├─ div                  when progressPercent is 100
│  ├─ nz-icon
│  ├─ h3                text from prop
│  └─ button            text from prop
├─ div                  when progressPercent is not 100
│  ├─ div
│  └─ div
│     └─ nz-icon
├─ div                  when progress is true
│  └─ div
│     └─ nz-progress
├─ div                  when visible is true
│  └─ div
│     ├─ div
│     │  ├─ div
│     │  │  ├─ nz-icon  when item.checked is true
│     │  │  └─ div      text from computed  ·  when item.checked is false
│     │  └─ div         text from prop
│     └─ nz-icon        when itemHighlight is true and item.onClick is true
├─ div                  when visible is true
└─ div                  when visible is false
   ├─ div               text from prop
   ├─ div
   │  ├─ button         text from prop
   │  └─ button         text from prop
   └─ div
      └─ label          text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-check-list-content** — Rhodist could not tell what kind of element \<nz-check-list-content> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **nz-icon** — Interactive, with no accessible name.
- (!) **nz-icon** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-progress** — Rhodist could not tell what kind of element \<nz-progress> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **nz-icon** — Interactive, with no accessible name.
- (!) **nz-icon** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCheckListContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCheckListContent: [0.93, 0.50] radius: 8, color: #1a7f37
    NzHashCode: [0.82, 0.30]
    NzUploadList: [0.71, 0.57]
    NzTableFilter: [0.65, 0.42]
    NzPaginationItem: [0.64, 0.80]
    NzCascaderOption: [0.58, 0.56]
    NzCheckList: [0.19, 0.47]
    NzCronExpressionPreview: [0.16, 0.32]
    ThemeEditor: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.43 | 1 | [NzHashCode](ng-zorro-antd-nzhashcode.md) |
| 0.43 | 1 | [NzUploadList](ng-zorro-antd-nzuploadlist.md) |
| 0.43 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.43 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.43 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.44 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.44 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.44 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.44 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.45 | 1 | [ComponentDecisionGuide](../leboncoin-spark-web/spark-componentdecisionguide.md) |
| 0.45 | 1 | [AccordionMultiHiddenUntilFoundTest](../sveltejs-kit/tests-accordionmultihiddenuntilfoundtest.md) |
| 0.45 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.45 | 1 | [AccordionHiddenUntilFoundTest](../sveltejs-kit/tests-accordionhiddenuntilfoundtest.md) |
| 0.45 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.46 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.46 | 1 | [ComponentGuide](../leboncoin-spark-web/spark-componentguide.md) |
| 0.46 | 1 | [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) |
| 0.46 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.46 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.46 | 1 | [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) |
| 0.46 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.46 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.47 | 1 | [DialogTest](../sveltejs-kit/tests-dialogtest.md) |
| 0.47 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.47 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.47 | 1 | [AlertDialogTest](../sveltejs-kit/tests-alertdialogtest.md) |
| 0.47 | 1 | [Home](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.47 | 1 | [ApiSection](../huntabyte-bits-ui/docs-apisection.md) |
| 0.48 | 1 | [TabsTest](../sveltejs-kit/tests-tabstest.md) |
| 0.48 | 2 | [AlertDialogForceMountTest](../sveltejs-kit/tests-alertdialogforcemounttest.md), [DialogForceMountTest](../sveltejs-kit/tests-dialogforcemounttest.md) |
| 0.48 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.48 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.48 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.48 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.48 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.48 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/check-list/check-list-content.component.ts`
- Read on 2026-12-02
- Fingerprint `45a1773de443`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
