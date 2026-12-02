---
component: leboncoin/spark-web#documentation/styling/EaseCurvePreview.tsx:EaseCurvePreview
name: EaseCurvePreview
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 52.75
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.8284
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.0714
  i18n: 0
  performance: 0.1535
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 18
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - license-compatibility
  - light-dependencies
  - lint-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabBackgroundLineDeprecated.swift:TabBackgroundLineDeprecated
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/raycast/icons/clipboard.svelte:Clipboard
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/raycast/icons/hammer.svelte:Hammer
  - ant-design/ant-design#components/popover/PurePanel.tsx:RawPurePanel
  - huntabyte/bits-ui#docs/src/lib/components/open-in-stackblitz.svelte:OpenInStackblitz
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 060cdf655f38
---

# EaseCurvePreview

[← all components](../../README.md) · 52.8 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title EaseCurvePreview
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["EaseCurvePreview"]{1.000, 0.800, 0.071, 0.000, 0.153, 0.828, 0.297, 0.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 3 of 3 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 4 | 15%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 83% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bezier, color, width, height, animationDuration, pauseDuration. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 115484 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 20634 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency weight | Performance | 42% | The component delivers little code from outside its own repository. | The component delivers 140.5 KB of code from outside its repository, most of it from d3-selection, d3-transition, d3-brush. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Lint violations | Code Quality | 55% | The component's code meets the organization's lint rules. | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Complexity | Code Quality | 55% | No function in the component is too complex to follow. | The most complex function scores 19 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `documentation/styling/EaseCurvePreview.tsx:37` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'margin.bottom', 'margin.left', 'margin.top', and 'margin.right' |
| `documentation/styling/EaseCurvePreview.tsx:125` | `oxc/erasing-op` | error | Unexpected erasing operation. This expression will always evaluate to zero. |
| `documentation/styling/EaseCurvePreview.tsx:228` | `oxc/erasing-op` | error | Unexpected erasing operation. This expression will always evaluate to zero. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div         text from computed
├─ svg
├─ div      1 styles, 1 hardcoded
│  └─ div
├─ div      4 styles, 2 hardcoded
├─ div      1 styles, 1 hardcoded
│  └─ div
└─ svg
   └─ line
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 1 hardcoded style value that could come from design tokens.
- (~) **div** — 2 hardcoded style values that could come from design tokens.
- (~) **div** — 1 hardcoded style value that could come from design tokens.
- (~) **line** — Rhodist could not tell what kind of element \<line> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title EaseCurvePreview
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    EaseCurvePreview: [0.93, 0.50] radius: 8, color: #1a7f37
    TabBackgroundLineDeprecated: [0.82, 0.76]
    Clipboard +1 tied: [0.60, 0.62]
    RawPurePanel: [0.41, 0.74]
    OpenInStackblitz: [0.14, 0.65]
    ProgressTrackerIndicatorView: [0.11, 0.59]
    TabApportionsSizeViewDeprecated +1 tied: [0.09, 0.90]
    Page · repo/ssr-testing: [0.09, 0.40]
    RatingDisplayStar: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [TabBackgroundLineDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.27 | 2 | [Clipboard](../huntabyte-bits-ui/docs-clipboard.md), [Hammer](../huntabyte-bits-ui/docs-hammer.md) |
| 0.28 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.29 | 1 | [OpenInStackblitz](../huntabyte-bits-ui/docs-openinstackblitz.md) |
| 0.29 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.30 | 2 | [TabApportionsSizeViewDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabapportionssizeviewdeprecated.md), [TabEqualSizeViewDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabequalsizeviewdeprecated.md) |
| 0.30 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-password-toggle-field-page-page.md) |
| 0.30 | 1 | [RatingDisplayStar](spark-ui-components-ratingdisplaystar.md) |
| 0.30 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.30 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.30 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.30 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.30 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.30 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.30 | 1 | [ProgressBarContentViewDeprecated](../leboncoin-spark-ios/sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.30 | 4 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.30 | 1 | [Steps](../ant-design-ant-design/antd-components-progress-steps-steps.md) |
| 0.30 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.30 | 1 | [ProgressIcon](../ant-design-ant-design/antd-progressicon.md) |
| 0.30 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.30 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.31 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.31 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.31 | 1 | [InternalTable](../ant-design-ant-design/antd-internaltable.md) |
| 0.31 | 1 | [ProgressTrackerTrackUIView](../leboncoin-spark-ios/spark-progresstrackertrackuiview.md) |
| 0.31 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.31 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.31 | 1 | [PopperContent](../radix-ui-primitives/radix-ui-react-popper-poppercontent.md) |
| 0.31 | 1 | [RadioButtonToggleUIView](../leboncoin-spark-ios/spark-radiobuttontoggleuiview.md) |
| 0.31 | 1 | [TimelineItem](../tusen-ai-naive-ui/naive-ui-timelineitem.md) |
| 0.31 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.32 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.32 | 1 | [Spin](../tusen-ai-naive-ui/naive-ui-spin.md) |
| 0.32 | 1 | [QrCode](../tusen-ai-naive-ui/naive-ui-qrcode.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `documentation/styling/EaseCurvePreview.tsx`
- Read on 2026-12-02
- Fingerprint `060cdf655f38`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
