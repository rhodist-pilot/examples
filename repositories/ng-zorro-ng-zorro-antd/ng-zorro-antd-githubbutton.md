---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/header/github-button.component.ts:GithubButton
name: GithubButton
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 68.72
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0.1
  i18n: 0.5
  performance: 0.9853
  resilience: 0
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - loading-state-handling
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor-link.component.ts:NzAnchorLink
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer-item.component.ts:FooterItem
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic-content-value.component.ts:NzStatisticContentValue
  - leboncoin/spark-web#packages/components/src/menu/MenuLinkItem.tsx:Menu.LinkItem
  - NG-ZORRO/ng-zorro-antd#components/upload/upload-btn.component.ts:NzUploadBtn
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f18b516ac18c
---

# GithubButton

[← all components](../../README.md) · 68.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title GithubButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["GithubButton"]{1.000, 1.000, 1.000, 0.100, 0.000, 0.985, 0.938, 1.000, 0.500, 0.000, 0.750, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 4 | 99% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
app-github-btn
├─ a            aria-hidden="true"
│  ├─ span      aria-hidden="true"
│  └─ span      name "Star"
└─ a            text from i18n
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **app-github-btn** — Rhodist could not tell what kind of element \<app-github-btn> is.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title GithubButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    GithubButton: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAnchorLink: [0.82, 0.68]
    FooterItem: [0.67, 0.48]
    NzStatisticContentValue: [0.24, 0.55]
    Menu.LinkItem: [0.18, 0.90]
    NzUploadBtn: [0.16, 0.37]
    SlideOver: [0.11, 0.47]
    UploadFile: [0.10, 0.20]
    InternalMenu: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.28 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.30 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.30 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.30 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.31 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.31 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.31 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.31 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.31 | 1 | [FormControl](../radix-ui-primitives/radix-ui-react-form-formcontrol.md) |
| 0.32 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.32 | 1 | [MenuItemIndicator](../radix-ui-primitives/radix-ui-react-menu-menuitemindicator.md) |
| 0.32 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.32 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.32 | 1 | [ContributorsList](ng-zorro-antd-contributorslist.md) |
| 0.32 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |
| 0.32 | 1 | [NzTabBody](ng-zorro-antd-nztabbody.md) |
| 0.32 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.32 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.32 | 1 | [DocPageHeader](../huntabyte-bits-ui/docs-docpageheader.md) |
| 0.32 | 1 | [App](ng-zorro-antd-app.md) |
| 0.32 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.33 | 1 | [NzModalClose](ng-zorro-antd-nzmodalclose.md) |
| 0.33 | 2 | [Carousel.NextButton](../leboncoin-spark-web/spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](../leboncoin-spark-web/spark-ui-components-carousel-prevbutton.md) |
| 0.33 | 2 | [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md), [MenuFilterRadioGroup](../mui-base-ui/base-ui-react-menufilterradiogroup.md) |
| 0.33 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.33 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.33 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.33 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.33 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.33 | 1 | [NzSkeletonElementImage](ng-zorro-antd-nzskeletonelementimage.md) |
| 0.33 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.33 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/header/github-button.component.ts`
- Read on 2026-12-02
- Fingerprint `f18b516ac18c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
