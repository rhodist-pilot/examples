---
component: shoelace-style/webawesome#packages/webawesome/src/components/number-ticker/number-ticker.ts:WaNumberTicker
name: WaNumberTicker
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 70.26
dimensions:
  accessibility: null
  api-design: 0.7357
  code-quality: 0.8792
  composition: 0.75
  dependencies: 0.5
  documentation: 0.2857
  i18n: 1
  performance: 0.1667
  resilience: 0.75
  security: 0.8261
  testing: 0.7692
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-naming
  - loading-state-handling
  - no-known-vulnerabilities
  - no-raw-markup
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/format-number/format-number.ts:WaFormatNumber
  - shoelace-style/webawesome#packages/webawesome/src/components/counter/counter.ts:WaCounter
  - shoelace-style/webawesome#packages/webawesome/src/components/qr-code/qr-code.ts:WaQrCode
  - tusen-ai/naive-ui#src/code/src/Code.tsx:Code
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter-trigger.component.ts:NzFilterTrigger
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e398bfd7ba9b
---

# WaNumberTicker

[← all components](../../README.md) · 70.3 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaNumberTicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["WaNumberTicker"]{1.000, 0.736, 0.286, 0.769, 0.167, 0.879, 0.500, 1.000, 0.750, 0.750, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 74% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 88% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: valueFormatter (event). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span  text from prop
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaNumberTicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaNumberTicker: [0.93, 0.50] radius: 8, color: #1a7f37
    WaFormatNumber: [0.82, 0.74]
    WaCounter: [0.57, 0.54]
    WaQrCode: [0.52, 0.69]
    Code: [0.41, 0.15]
    NzFilterTrigger: [0.32, 0.10]
    WaFormatBytes: [0.21, 0.48]
    WaFormatDate: [0.09, 0.60]
    WaStepper: [0.08, 0.79]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [WaFormatNumber](awesome-me-webawesome-waformatnumber.md) |
| 0.35 | 1 | [WaCounter](awesome-me-webawesome-wacounter.md) |
| 0.36 | 1 | [WaQrCode](awesome-me-webawesome-waqrcode.md) |
| 0.37 | 1 | [Code](../tusen-ai-naive-ui/naive-ui-code.md) |
| 0.37 | 1 | [NzFilterTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfiltertrigger.md) |
| 0.38 | 1 | [WaFormatBytes](awesome-me-webawesome-waformatbytes.md) |
| 0.39 | 1 | [WaFormatDate](awesome-me-webawesome-waformatdate.md) |
| 0.39 | 1 | [WaStepper](awesome-me-webawesome-wastepper.md) |
| 0.39 | 1 | [TreeNodeCheckbox](../tusen-ai-naive-ui/naive-ui-treenodecheckbox.md) |
| 0.40 | 1 | [WaAvatar](awesome-me-webawesome-waavatar.md) |
| 0.40 | 1 | [SlotMachineNumber](../tusen-ai-naive-ui/naive-ui-slotmachinenumber.md) |
| 0.40 | 1 | [NzTreeNodeCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodecheckbox.md) |
| 0.40 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.40 | 1 | [WaRelativeTime](awesome-me-webawesome-warelativetime.md) |
| 0.41 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.41 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.41 | 1 | [Badge](../leboncoin-spark-android/spark-badge.md) |
| 0.41 | 1 | [RatingSimple](../leboncoin-spark-android/spark-ratingsimple.md) |
| 0.41 | 1 | [ComponentItem](../leboncoin-spark-android/spark-catalog-componentitem.md) |
| 0.41 | 1 | [TransferList](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.41 | 1 | [NzDivider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdivider.md) |
| 0.41 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.41 | 1 | [Avatar](../tusen-ai-naive-ui/naive-ui-avatar.md) |
| 0.41 | 1 | [RatingDisplayView](../leboncoin-spark-ios/sparkcomponentrating-ratingdisplayview.md) |
| 0.41 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.41 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.41 | 2 | [NzSliderMarks](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidermarks.md), [NzSliderStep](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderstep.md) |
| 0.41 | 1 | [NzFloatButtonTop](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttontop.md) |
| 0.42 | 1 | [RatingSimpleLarge](../leboncoin-spark-android/spark-ratingsimplelarge.md) |
| 0.42 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.42 | 1 | [WaPagination](awesome-me-webawesome-wapagination.md) |
| 0.42 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.42 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.42 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.42 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.42 | 1 | [Spin](../tusen-ai-naive-ui/naive-ui-spin.md) |
| 0.42 | 1 | [NumberAnimation](../tusen-ai-naive-ui/naive-ui-numberanimation.md) |
| 0.42 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/number-ticker/number-ticker.ts`
- Read on 2026-12-02
- Fingerprint `e398bfd7ba9b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
