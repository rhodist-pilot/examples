---
component: angular/components#fesm2022/scrolling.mjs:CdkVirtualScrollViewport
name: CdkVirtualScrollViewport
repository: angular/components
origin: installed
owner: null
ownerSource: null
version: 22.3.0
score: 42.53
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.6875
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.25
  security: 1
  testing: 0
  token-compliance: 0.1943
  versioning: null
findings: 18
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - rtl-layout-awareness
  - small-files
  - spacing-tokens
  - ssr-compatibility
  - state-coverage
  - test-existence
  - theme-compatibility
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:IconButtonNestedSlottable
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:ButtonNestedSlottable
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:ButtonNestedSlottable
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-cell.ts:NzListItemExtra
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/nav-progress-bar/nav-progress-bar.component.ts:NavProgressBar
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1308dfacdc99
---

# CdkVirtualScrollViewport

[← all components](../../README.md) · 42.5 · angular · angular/components

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CdkVirtualScrollViewport
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CdkVirtualScrollViewport"]{0.194, 0.667, 0.000, 0.000, 1.000, 0.688, 1.000, 0.000, 0.250, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 19%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 | 100% |
| Code Quality | 0.08 | 70% | 4 of 6 | 69%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: orientation, onScrolledIndexChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 9 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1371 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 50% | Every input declares its type. | Add types to every public input. Untyped: orientation. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 42% | Raw bundle is 66338 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
cdk-virtual-scroll-viewport  34 styles, 34 hardcoded
├─ div                       35 styles, 35 hardcoded
│  └─ ng-content             slot: default
└─ div                       1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **cdk-virtual-scroll-viewport** — Rhodist could not tell what kind of element \<cdk-virtual-scroll-viewport> is.
- (~) **cdk-virtual-scroll-viewport** — 34 hardcoded style values that could come from design tokens.
- (~) **div** — 35 hardcoded style values that could come from design tokens.
- (~) **div** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CdkVirtualScrollViewport
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CdkVirtualScrollViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonNestedSlottable · repo/ssr-testing: [0.82, 0.45]
    ButtonNestedSlottable · repo/ssr-testing +1 tied: [0.43, 0.52]
    NzListItemExtra: [0.34, 0.90]
    NavProgressBar: [0.19, 0.71]
    ButtonSlottable · repo/ssr-testing +1 tied: [0.17, 0.55]
    ScrollAreaThumb: [0.13, 0.78]
    IconButtonNestedSlottable · repo/ssr-testing: [0.12, 0.50]
    Page: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [IconButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) |
| 0.29 | 2 | [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md), [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) |
| 0.30 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.31 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.31 | 2 | [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md), [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonslottable.md) |
| 0.31 | 1 | [ScrollAreaThumb](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.31 | 1 | [IconButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-iconbuttonnestedslottable.md) |
| 0.31 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.32 | 1 | [ScrollAreaScrollbar](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.32 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.32 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.32 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.32 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.32 | 11 | [NzAvatarGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklistbutton.md), [NzContent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcontent.md), [NzFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfooter.md), [NzFormSplit](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.32 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.32 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.32 | 1 | [NzFormItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitem.md) |
| 0.32 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.32 | 2 | [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md), [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkslottable.md) |
| 0.32 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.32 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.33 | 3 | [Combobox.Portal](../leboncoin-spark-web/spark-ui-components-combobox-portal.md), [Dropdown.Portal](../leboncoin-spark-web/spark-ui-components-dropdown-portal.md), [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) |
| 0.33 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.33 | 1 | [Meter.Track](../leboncoin-spark-web/spark-ui-components-meter-track.md) |
| 0.33 | 1 | [CheckboxIndicator](../radix-ui-primitives/radix-ui-react-checkbox-checkboxindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `fesm2022/scrolling.mjs`
- Read on 2026-12-02
- Fingerprint `1308dfacdc99`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
