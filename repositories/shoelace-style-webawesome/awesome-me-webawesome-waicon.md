---
component: shoelace-style/webawesome#packages/webawesome/src/components/icon/icon.ts:WaIcon
name: WaIcon
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 71.44
dimensions:
  accessibility: 0.6667
  api-design: 0.9111
  code-quality: 0.9042
  composition: 0.375
  dependencies: 0.5
  documentation: 0.2857
  i18n: null
  performance: 0.1667
  resilience: 0.75
  security: 0.8696
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - loading-state-handling
  - no-direct-markup
  - no-known-vulnerabilities
  - semantic-elements
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/qr-code/qr-code.ts:WaQrCode
  - shoelace-style/webawesome#packages/webawesome/src/components/avatar/avatar.ts:WaAvatar
  - shoelace-style/webawesome#packages/webawesome/src/components/include/include.ts:WaInclude
  - shoelace-style/webawesome#packages/webawesome/src/components/format-number/format-number.ts:WaFormatNumber
  - shoelace-style/webawesome#packages/webawesome/src/components/format-date/format-date.ts:WaFormatDate
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e5061f912a40
---

# WaIcon

[← all components](../../README.md) · 71.4 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaIcon"]{0.667, 1.000, 0.911, 0.286, 0.740, 0.167, 0.904, 0.500, 0.750, 0.375, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 91% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 90% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Markup written around the framework | Security | 0% | The component writes content through its framework, never straight into the render tree. | Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 120381 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 23656 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
wa-icon  role="img"  ·  aria-label="(dynamic)"  ·  aria-hidden="true"
└─ svg
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    WaQrCode: [0.82, 0.54]
    WaAvatar: [0.41, 0.53]
    WaInclude: [0.40, 0.44]
    WaFormatNumber: [0.39, 0.55]
    WaFormatDate: [0.26, 0.51]
    RatingDisplayView: [0.15, 0.90]
    WaNumberTicker: [0.11, 0.48]
    Layout.Content +2 tied: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [WaQrCode](awesome-me-webawesome-waqrcode.md) |
| 0.41 | 1 | [WaAvatar](awesome-me-webawesome-waavatar.md) |
| 0.41 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.41 | 1 | [WaFormatNumber](awesome-me-webawesome-waformatnumber.md) |
| 0.42 | 1 | [WaFormatDate](awesome-me-webawesome-waformatdate.md) |
| 0.43 | 1 | [RatingDisplayView](../leboncoin-spark-ios/sparkcomponentrating-ratingdisplayview.md) |
| 0.43 | 1 | [WaNumberTicker](awesome-me-webawesome-wanumberticker.md) |
| 0.43 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.44 | 2 | [FloatingArrow · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingarrow.md), [FloatingArrow · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingarrow.md) |
| 0.44 | 1 | [SparkDivider](../leboncoin-spark-ios/sparkcomponentdivider-sparkdivider.md) |
| 0.44 | 1 | [WaFormatBytes](awesome-me-webawesome-waformatbytes.md) |
| 0.45 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.45 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.45 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.45 | 1 | [WebAwesomeElement](awesome-me-webawesome-webawesomeelement.md) |
| 0.45 | 1 | [ConfiguredCard](../leboncoin-spark-android/spark-catalog-configuredcard.md) |
| 0.45 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.45 | 1 | [WaRelativeTime](awesome-me-webawesome-warelativetime.md) |
| 0.45 | 1 | [NzQrcodeCanvas](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) |
| 0.45 | 1 | [MultipleCircle](../tusen-ai-naive-ui/naive-ui-multiplecircle.md) |
| 0.46 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.46 | 1 | [WaTimeline](awesome-me-webawesome-watimeline.md) |
| 0.46 | 1 | [ConfiguredRebrandedButton](../leboncoin-spark-android/spark-catalog-configuredrebrandedbutton.md) |
| 0.46 | 1 | [WaStepper](awesome-me-webawesome-wastepper.md) |
| 0.46 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.46 | 1 | [SparkProgressBarIndeterminate](../leboncoin-spark-ios/sparkcomponentprogressbar-sparkprogressbarindeterminate.md) |
| 0.46 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.46 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.46 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.46 | 1 | [Progress](../tusen-ai-naive-ui/naive-ui-progress.md) |
| 0.46 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.46 | 1 | [PasswordToggleFieldIcon](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldicon.md) |
| 0.46 | 1 | [TransferList](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.46 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.47 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.47 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.47 | 1 | [TextLinkView](../leboncoin-spark-ios/sparkcomponenttextlink-textlinkview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/icon/icon.ts`
- Read on 2026-12-02
- Fingerprint `e5061f912a40`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
