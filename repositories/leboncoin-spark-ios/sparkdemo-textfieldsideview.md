---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/TextField/Common/View/TextFieldSideView.swift:TextFieldSideView
name: TextFieldSideView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 85.57
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 6
failing:
  - component-description
  - composed-content
  - element-access
  - input-documentation
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/Deprecated/DividerView.swift:DividerView
  - ant-design/ant-design#components/skeleton/Avatar.tsx:Skeleton.Avatar
  - sveltejs/kit#tests/src/tests/portal/portal-test.svelte:PortalTest
  - leboncoin/spark-ios#Modules/Components/DotsIndicator/Sources/Core/View/Internal/DotsIndicatorDot.swift:DotsIndicatorDot
  - shoelace-style/webawesome#packages/webawesome/src/components/skeleton/skeleton.ts:WaSkeleton
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 7c96e4e9ac87
---

# TextFieldSideView

[← all components](../../README.md) · 85.6 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextFieldSideView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TextFieldSideView"]{1.000, 0.800, 0.286, 0.920, 1.000, 1.000, 1.000, 1.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isAddon, side, sideViewContent, theme. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 1 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
EmptyView  when self.sideViewContent is 'none'
self       when self.sideViewContent is 'button'
self       when self.sideViewContent is 'text'
self       when self.sideViewContent is 'image'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TextFieldSideView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextFieldSideView: [0.93, 0.50] radius: 8, color: #1a7f37
    DividerView: [0.82, 0.43]
    Skeleton.Avatar: [0.82, 0.45]
    PortalTest: [0.77, 0.17]
    DotsIndicatorDot: [0.55, 0.39]
    WaSkeleton: [0.37, 0.42]
    Home · playground-react +2 tied: [0.15, 0.10]
    PurePanel: [0.09, 0.31]
    NzEmbedEmpty: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.30 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.30 | 1 | [PortalTest](../sveltejs-kit/tests-portaltest.md) |
| 0.31 | 1 | [DotsIndicatorDot](sparkcomponentdotsindicator-dotsindicatordot.md) |
| 0.31 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.32 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.32 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.32 | 1 | [NzEmbedEmpty](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzembedempty.md) |
| 0.32 | 1 | [WaTag](../shoelace-style-webawesome/awesome-me-webawesome-watag.md) |
| 0.33 | 1 | [SpinnerView](sparkcomponentspinner-spinnerview.md) |
| 0.33 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.33 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.33 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.33 | 1 | [RatingDisplayStar](../leboncoin-spark-web/spark-ui-components-ratingdisplaystar.md) |
| 0.33 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.33 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |
| 0.33 | 1 | [WaCallout](../shoelace-style-webawesome/awesome-me-webawesome-wacallout.md) |
| 0.33 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.33 | 1 | [WaToast](../shoelace-style-webawesome/awesome-me-webawesome-watoast.md) |
| 0.33 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.33 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.34 | 3 | [BorderIllustrationView](sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](sparkdemo-cornerradiusillustrationview.md) |
| 0.34 | 1 | [RatingStarView](sparkcomponentrating-ratingstarview.md) |
| 0.34 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.34 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.34 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.34 | 1 | [SliderDemoCustomSteps](../huntabyte-bits-ui/docs-sliderdemocustomsteps.md) |
| 0.34 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.34 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.34 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.34 | 1 | [Grid](../tusen-ai-naive-ui/naive-ui-grid.md) |
| 0.34 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.34 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.34 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.34 | 1 | [ConfiguredBottomSheet](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Components/TextField/Common/View/TextFieldSideView.swift`
- Read on 2026-12-02
- Fingerprint `7c96e4e9ac87`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
