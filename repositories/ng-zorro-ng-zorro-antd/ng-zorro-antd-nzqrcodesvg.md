---
component: NG-ZORRO/ng-zorro-antd#components/qr-code/qrcode-svg.component.ts:NzQrcodeSvg
name: NzQrcodeSvg
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 56.23
dimensions:
  accessibility: 0.375
  api-design: 0.9778
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.7301
  resilience: 0.8889
  security: 0.8696
  testing: 0.4
  token-compliance: 0.2743
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - image-name
  - input-documentation
  - labels-from-page
  - semantic-elements
  - state-coverage
  - text-overflow-handling
  - theme-compatibility
  - tree-shakability
  - typography-tokens
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/qr-code/qrcode-canvas.component.ts:NzQrcodeCanvas
  - NG-ZORRO/ng-zorro-antd#components/layout/sider-trigger.component.ts:NzSiderTrigger
  - shoelace-style/webawesome#packages/webawesome/src/components/qr-code/qr-code.ts:WaQrCode
  - tusen-ai/naive-ui#src/time/src/Time.ts:Time
  - NG-ZORRO/ng-zorro-antd#components/experimental/image/image.component.ts:NzImageView
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 15a299b6ba05
---

# NzQrcodeSvg

[← all components](../../README.md) · 56.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzQrcodeSvg
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzQrcodeSvg"]{0.375, 0.274, 0.978, 0.000, 0.400, 0.730, 1.000, 1.000, 0.000, 0.889, 0.750, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 5 | 38%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 98% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 | 73% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 89% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, color, bgColor, imageSettings, size, margin, calculatedImageSettings, cells, numCells. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 7% | Raw bundle is 44019 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
:svg:svg       role="img"
├─ :svg:path
├─ :svg:path
└─ :svg:image  when shouldShowIcon is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **:svg:svg** — Image with no alternative text.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:image** — Rhodist could not tell what kind of element <:svg:image> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzQrcodeSvg
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzQrcodeSvg: [0.93, 0.50] radius: 8, color: #1a7f37
    NzQrcodeCanvas: [0.82, 0.51]
    NzSiderTrigger: [0.37, 0.82]
    WaQrCode: [0.10, 0.88]
    Time: [0.10, 0.70]
    NzImageView: [0.09, 0.90]
    QrCode: [0.09, 0.64]
    NzTreeDropIndicator: [0.09, 0.81]
    NotificationProvider: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [NzQrcodeCanvas](ng-zorro-antd-nzqrcodecanvas.md) |
| 0.25 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.30 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.30 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.30 | 1 | [NzImageView](ng-zorro-antd-nzimageview.md) |
| 0.30 | 1 | [QrCode](../tusen-ai-naive-ui/naive-ui-qrcode.md) |
| 0.30 | 1 | [NzTreeDropIndicator](ng-zorro-antd-nztreedropindicator.md) |
| 0.30 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.31 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.31 | 1 | [Badge](../leboncoin-spark-android/spark-badge.md) |
| 0.31 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.31 | 1 | [Avatar.Action](../leboncoin-spark-web/spark-ui-components-avatar-action.md) |
| 0.31 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.32 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.32 | 1 | [DescriptionsItem](../tusen-ai-naive-ui/naive-ui-descriptionsitem.md) |
| 0.33 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.33 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.33 | 1 | [NzSliderTrack](ng-zorro-antd-nzslidertrack.md) |
| 0.33 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.33 | 1 | [RatingFull](../leboncoin-spark-android/spark-ratingfull.md) |
| 0.33 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.33 | 1 | [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) |
| 0.33 | 1 | [Text](../leboncoin-spark-android/spark-core-text.md) |
| 0.33 | 1 | [ThemingIcon](ng-zorro-antd-themingicon.md) |
| 0.33 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.33 | 1 | [MotionWrapper](../tusen-ai-naive-ui/naive-ui-motionwrapper.md) |
| 0.33 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.33 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.33 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.33 | 1 | [Spin](../tusen-ai-naive-ui/naive-ui-spin.md) |
| 0.33 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-src-avatar-group-src-avatargroup-avatargroup.md) |
| 0.33 | 1 | [NzTabBody](ng-zorro-antd-nztabbody.md) |
| 0.33 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.34 | 1 | [Circular](../leboncoin-spark-android/spark-circular.md) |
| 0.34 | 1 | [NScrollbar](../tusen-ai-naive-ui/naive-ui-nscrollbar.md) |
| 0.34 | 5 | [DismissibleDrawerSheet](../leboncoin-spark-android/spark-dismissibledrawersheet.md), [ModalDrawerSheet](../leboncoin-spark-android/spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](../leboncoin-spark-android/spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](../leboncoin-spark-android/spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](../leboncoin-spark-android/spark-sparkpermanentdrawersheet.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/qr-code/qrcode-svg.component.ts`
- Read on 2026-12-02
- Fingerprint `15a299b6ba05`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
