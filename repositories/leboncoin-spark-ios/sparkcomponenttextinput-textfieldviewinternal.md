---
component: leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldViewInternal.swift:TextFieldViewInternal
name: TextFieldViewInternal
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 62.47
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.4
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0.54
  token-compliance: 0.25
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - border-tokens
  - color-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarContentViewDeprecated.swift:ProgressBarContentViewDeprecated
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarCompany.kt:CompanyAvatarPlaceholder
  - radix-ui/primitives#packages/react/popper/src/popper.tsx:PopperContent
  - leboncoin/spark-ios#Modules/Components/SegmentedControl/Sources/Core/View/Internal/SparkSegmentedControlItemAccessibilityRenderer.swift:SparkSegmentedControlItemAccessibilityRenderer
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/SwiftUI/Internal/SparkTabItemAccessibilityRenderer.swift:SparkTabItemAccessibilityRenderer
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 26a5faaece75
---

# TextFieldViewInternal

[← all components](../../README.md) · 62.5 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextFieldViewInternal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["TextFieldViewInternal"]{0.250, 0.500, 0.400, 0.540, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 25%, below threshold |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ZStack          4 styles
├─ self
└─ contentView
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **contentView** — Rhodist could not tell what kind of element \<contentView> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TextFieldView](sparkcomponenttextinput-textfieldview.md) | 70.8 |

## How it compares

```mermaid
quadrantChart
    title TextFieldViewInternal
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextFieldViewInternal: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressBarContentViewDeprecated: [0.82, 0.90]
    CompanyAvatarPlaceholder: [0.52, 0.85]
    PopperContent: [0.42, 0.61]
    SparkSegmentedControlItemAccessibilityRenderer +1 tied: [0.36, 0.69]
    SparkSegmentedControlItemRenderer: [0.36, 0.69]
    PopoverViewDeprecated: [0.35, 0.45]
    ScrollAreaViewport: [0.27, 0.47]
    PopperAnchor: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [ProgressBarContentViewDeprecated](sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.21 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.22 | 1 | [PopperContent](../radix-ui-primitives/radix-ui-react-popper-poppercontent.md) |
| 0.22 | 2 | [SparkSegmentedControlItemAccessibilityRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemaccessibilityrenderer.md), [SparkTabItemAccessibilityRenderer](sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.22 | 1 | [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.22 | 1 | [PopoverViewDeprecated](sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.23 | 1 | [ScrollAreaViewport](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareaviewport.md) |
| 0.24 | 1 | [PopperAnchor](../radix-ui-primitives/radix-ui-react-popper-popperanchor.md) |
| 0.25 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.25 | 1 | [ShapeSample](../leboncoin-spark-android/spark-catalog-shapesample.md) |
| 0.25 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.26 | 1 | [TabBackgroundLineDeprecated](sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.26 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.26 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.26 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.26 | 1 | [SegmentedGaugeSegmentUIView](spark-segmentedgaugesegmentuiview.md) |
| 0.26 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.26 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.26 | 2 | [MenuLabel](../radix-ui-primitives/radix-ui-react-menu-menulabel.md), [ProgressIndicator](../radix-ui-primitives/radix-ui-react-progress-progressindicator.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.27 | 1 | [InternalTable](../ant-design-ant-design/antd-internaltable.md) |
| 0.27 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.27 | 1 | [RatingDisplayStar](../leboncoin-spark-web/spark-ui-components-ratingdisplaystar.md) |
| 0.27 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.27 | 2 | [ToastDescription](../radix-ui-primitives/radix-ui-react-toast-toastdescription.md), [ToastTitle](../radix-ui-primitives/radix-ui-react-toast-toasttitle.md) |
| 0.27 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.27 | 1 | [PreviewFileIcon](../leboncoin-spark-android/spark-previewfileicon.md) |
| 0.27 | 1 | [SliderThumbProvider](../radix-ui-primitives/radix-ui-react-slider-sliderthumbprovider.md) |
| 0.27 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.27 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-password-toggle-field-page-page.md) |
| 0.27 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.28 | 1 | [NavigationMenuList](../radix-ui-primitives/radix-ui-react-navigation-menu-navigationmenulist.md) |
| 0.28 | 1 | [TabApportionsSizeViewDeprecated](sparkcomponenttab-tabapportionssizeviewdeprecated.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldViewInternal.swift`
- Read on 2026-12-02
- Fingerprint `26a5faaece75`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
