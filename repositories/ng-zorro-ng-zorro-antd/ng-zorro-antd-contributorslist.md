---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/contributors-list/contributors-list.component.ts:ContributorsList
name: ContributorsList
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 64.07
dimensions:
  accessibility: 0.6923
  api-design: 1
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: 1
  performance: 0.9812
  resilience: 0
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - link-name
  - loading-state-handling
  - ssr-compatibility
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Color/ColorView.swift:ColorView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/ThemeView.swift:ThemeView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/FileUpload/Main/View/FileUploadComponentsView.swift:FileUploadComponentsView
  - huntabyte/bits-ui#docs/src/lib/components/toc/toc-tree.svelte:TocTree
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Typography/TypographyView.swift:TypographyView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ed4e0217dbde
---

# ContributorsList

[← all components](../../README.md) · 64.1 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ContributorsList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ContributorsList"]{0.692, 1.000, 1.000, 0.100, 0.000, 0.981, 0.938, 1.000, 1.000, 0.000, 0.375, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 98% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Link names | Accessibility | 0% | Every link has a name assistive technology can announce. | Give every link a name assistive technology can announce, one that says where it goes: visible text, a labeling attribute, or a labeling relationship. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ul
└─ a
   └─ nz-avatar
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **a** — Interactive, with no accessible name.
- (~) **nz-avatar** — Rhodist could not tell what kind of element \<nz-avatar> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ContributorsList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ContributorsList: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorView: [0.82, 0.64]
    ThemeView: [0.74, 0.68]
    FileUploadComponentsView: [0.55, 0.70]
    TocTree: [0.27, 0.47]
    TypographyView: [0.24, 0.78]
    DimsView +2 tied: [0.23, 0.90]
    NzListItemActions: [0.18, 0.70]
    Ol · naive-ui +1 tied: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [ColorView](../leboncoin-spark-ios/sparkdemo-colorview.md) |
| 0.23 | 1 | [ThemeView](../leboncoin-spark-ios/sparkdemo-themeview.md) |
| 0.25 | 1 | [FileUploadComponentsView](../leboncoin-spark-ios/sparkdemo-fileuploadcomponentsview.md) |
| 0.28 | 1 | [TocTree](../huntabyte-bits-ui/docs-toctree.md) |
| 0.28 | 1 | [TypographyView](../leboncoin-spark-ios/sparkdemo-typographyview.md) |
| 0.29 | 3 | [DimsView](../leboncoin-spark-ios/sparkdemo-dimsview.md), [ElevationView](../leboncoin-spark-ios/sparkdemo-elevationview.md), [LayoutView](../leboncoin-spark-ios/sparkdemo-layoutview.md) |
| 0.29 | 1 | [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) |
| 0.30 | 2 | [Ol · naive-ui](../tusen-ai-naive-ui/naive-ui-ol.md), [Ul · naive-ui](../tusen-ai-naive-ui/naive-ui-ul.md) |
| 0.31 | 1 | [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) |
| 0.31 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.31 | 2 | [ListContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-listcontent.md), [ListContent · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-listcontent.md) |
| 0.32 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.32 | 1 | [FeatureTogglesView](../leboncoin-spark-ios/sparkdemo-featuretogglesview.md) |
| 0.32 | 2 | [Ol · docs](../huntabyte-bits-ui/docs-ol.md), [Ul · docs](../huntabyte-bits-ui/docs-ul.md) |
| 0.32 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.32 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.32 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.32 | 1 | [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) |
| 0.32 | 1 | [BorderView](../leboncoin-spark-ios/sparkdemo-borderview.md) |
| 0.32 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.33 | 2 | [DatePickerSpreadPropsTest](../sveltejs-kit/tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](../sveltejs-kit/tests-timefieldspreadpropstest.md) |
| 0.33 | 3 | [DateRangeFieldSpreadPropsTest](../sveltejs-kit/tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](../sveltejs-kit/tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](../sveltejs-kit/tests-timerangefieldspreadpropstest.md) |
| 0.33 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.33 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.33 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.33 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.33 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/contributors-list/contributors-list.component.ts`
- Read on 2026-12-02
- Fingerprint `ed4e0217dbde`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
