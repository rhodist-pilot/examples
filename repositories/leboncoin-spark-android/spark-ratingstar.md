---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingStar.kt:RatingStar
name: RatingStar
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 71.33
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.625
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 0.25
  versioning: null
findings: 9
failing:
  - border-tokens
  - color-tokens
  - component-description
  - composed-content
  - few-runtime-dependencies
  - locale-aware-formatting
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt:HorizontalDivider
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt:VerticalDivider
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeView.swift:BadgeView
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarCompany.kt:CompanyAvatarPlaceholder
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/CircularProgressIndicator.kt:SparkCircularProgressIndicator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: caaf9b95077b
---

# RatingStar

[← all components](../../README.md) · 71.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title RatingStar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["RatingStar"]{1.000, 0.250, 1.000, 0.625, 0.860, 0.333, 1.000, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 25%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Icon     when state is 'Full'  ·  2 styles
Icon     when state is 'Empty'  ·  2 styles
Box      when state is 'Half'
├─ Icon  3 styles
└─ Icon  3 styles
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title RatingStar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RatingStar: [0.93, 0.50] radius: 8, color: #1a7f37
    HorizontalDivider +1 tied: [0.82, 0.42]
    BadgeView: [0.54, 0.37]
    CompanyAvatarPlaceholder: [0.51, 0.72]
    SparkCircularProgressIndicator: [0.27, 0.90]
    TextFieldIcon: [0.24, 0.71]
    DragHandle: [0.15, 0.45]
    SpinnerView: [0.08, 0.41]
    Indicator · spark: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.30 | 1 | [BadgeView](../leboncoin-spark-ios/sparkcomponentbadge-badgeview.md) |
| 0.30 | 1 | [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) |
| 0.32 | 1 | [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) |
| 0.32 | 1 | [TextFieldIcon](spark-textfieldicon.md) |
| 0.32 | 1 | [DragHandle](spark-draghandle.md) |
| 0.33 | 1 | [SpinnerView](../leboncoin-spark-ios/sparkcomponentspinner-spinnerview.md) |
| 0.33 | 1 | [Indicator · spark](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.33 | 1 | [Cell](spark-cell.md) |
| 0.33 | 1 | [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) |
| 0.34 | 1 | [Handle](spark-handle.md) |
| 0.34 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.34 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.34 | 1 | [TabBackgroundLineDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.34 | 1 | [FileUploadPreviewWebViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewwebviewer.md) |
| 0.34 | 1 | [SparkSpinner](../leboncoin-spark-ios/sparkcomponentspinner-sparkspinner.md) |
| 0.34 | 1 | [SparkProgressbar](spark-sparkprogressbar.md) |
| 0.34 | 1 | [TagView](../leboncoin-spark-ios/sparkcomponenttag-tagview.md) |
| 0.35 | 1 | [TextFieldViewInternal](../leboncoin-spark-ios/sparkcomponenttextinput-textfieldviewinternal.md) |
| 0.35 | 1 | [PreviewFileIcon](spark-previewfileicon.md) |
| 0.35 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.35 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.35 | 1 | [ShapeSample](spark-catalog-shapesample.md) |
| 0.35 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.35 | 1 | [Avatar](../acme-design-system/acme-react-avatar.md) |
| 0.35 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.35 | 1 | [Badge](spark-badge.md) |
| 0.35 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slider-page-page.md) |
| 0.35 | 1 | [RatingStarView](../leboncoin-spark-ios/sparkcomponentrating-ratingstarview.md) |
| 0.35 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.35 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.35 | 1 | [CheckboxControlUIView](../leboncoin-spark-ios/spark-checkboxcontroluiview.md) |
| 0.36 | 1 | [ProgressTrackerTrackUIView](../leboncoin-spark-ios/spark-progresstrackertrackuiview.md) |
| 0.36 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.36 | 1 | [Img](../huntabyte-bits-ui/docs-img.md) |
| 0.36 | 1 | [ProgressTrackerTrackView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackertrackview.md) |
| 0.36 | 1 | [NzQrcodeCanvas](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) |
| 0.36 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingStar.kt`
- Read on 2026-12-02
- Fingerprint `caaf9b95077b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
