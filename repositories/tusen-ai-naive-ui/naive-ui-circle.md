---
component: tusen-ai/naive-ui#src/progress/src/Circle.tsx:Circle
name: Circle
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 67.3
dimensions:
  accessibility: 0.8
  api-design: 0.7557
  code-quality: 0.95
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/progress/src/MultipleCircle.tsx:MultipleCircle
  - tusen-ai/naive-ui#src/progress/src/Line.tsx:Line
  - tusen-ai/naive-ui#src/menu/src/MenuOptionContent.tsx:MenuOptionContent
  - tusen-ai/naive-ui#src/drawer/src/DrawerContent.tsx:DrawerContent
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-node-title.component.ts:NzTreeNodeTitle
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 70fb92447dab
---

# Circle

[← all components](../../README.md) · 67.3 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Circle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Circle"]{0.800, 1.000, 0.756, 0.143, 0.000, 0.500, 0.950, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 · 1 could not be checked | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 76% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 95% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, status, strokeWidth, fillColor, railColor, railStyle, percentage, offsetDegree, showIndicator, indicatorTextColor, unit, viewBoxWidth, gapDegree, gapOffsetDegree. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'status', 'gapDegree', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

15 elements, nested 6 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                  role="none"
├─ div               aria-hidden="true"
│  └─ div
│     └─ svg
│        ├─ g
│        │  └─ path
│        └─ g
│           └─ path
└─ div               conditionally rendered
   ├─ div            conditionally rendered  ·  role="none"
   ├─ div            conditionally rendered  ·  aria-hidden="true"
   │  └─ NBaseIcon
   └─ div            conditionally rendered  ·  role="none"
      ├─ span
      └─ span
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NBaseIcon | `../../_internal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Progress](naive-ui-progress.md) | 65.3 |

## How it compares

```mermaid
quadrantChart
    title Circle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Circle: [0.93, 0.50] radius: 8, color: #1a7f37
    MultipleCircle: [0.82, 0.60]
    Line: [0.65, 0.44]
    MenuOptionContent: [0.32, 0.41]
    DrawerContent: [0.29, 0.50]
    NzTreeNodeTitle: [0.21, 0.85]
    Progress · naive-ui: [0.16, 0.40]
    WaProgressRing: [0.11, 0.82]
    BreadcrumbItem: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [MultipleCircle](naive-ui-multiplecircle.md) |
| 0.23 | 1 | [Line](naive-ui-line.md) |
| 0.33 | 1 | [MenuOptionContent](naive-ui-menuoptioncontent.md) |
| 0.34 | 1 | [DrawerContent](naive-ui-drawercontent.md) |
| 0.36 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.38 | 1 | [Progress · naive-ui](naive-ui-progress.md) |
| 0.39 | 1 | [WaProgressRing](../shoelace-style-webawesome/awesome-me-webawesome-waprogressring.md) |
| 0.40 | 1 | [BreadcrumbItem](naive-ui-breadcrumbitem.md) |
| 0.40 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.41 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.41 | 1 | [QrCode](naive-ui-qrcode.md) |
| 0.41 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.41 | 1 | [Space](naive-ui-space.md) |
| 0.41 | 1 | [Label.RequiredIndicator](../leboncoin-spark-web/spark-ui-components-label-requiredindicator.md) |
| 0.41 | 1 | [Code](naive-ui-code.md) |
| 0.42 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.42 | 1 | [Arrow](../huntabyte-bits-ui/bits-ui-arrow.md) |
| 0.42 | 1 | [TimelineItem](naive-ui-timelineitem.md) |
| 0.42 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.42 | 1 | [UploadFile](naive-ui-uploadfile.md) |
| 0.42 | 1 | [SparkUISnackbar](../leboncoin-spark-ios/spark-sparkuisnackbar.md) |
| 0.42 | 1 | [Result](naive-ui-result.md) |
| 0.42 | 1 | [SparkUISegmentedGauge](../leboncoin-spark-ios/spark-sparkuisegmentedgauge.md) |
| 0.42 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.42 | 2 | [SparkUIRatingDisplay](../leboncoin-spark-ios/spark-sparkuiratingdisplay.md), [SparkUIXXX](../leboncoin-spark-ios/spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.42 | 1 | [InputOTP.Slot](../leboncoin-spark-web/spark-ui-components-inputotp-slot.md) |
| 0.42 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.43 | 1 | [Cell](naive-ui-cell.md) |
| 0.43 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.43 | 1 | [WaTab](../shoelace-style-webawesome/awesome-me-webawesome-watab.md) |
| 0.43 | 2 | [FloatingArrow · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingarrow.md), [FloatingArrow · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingarrow.md) |
| 0.43 | 1 | [WaProgressBar](../shoelace-style-webawesome/awesome-me-webawesome-waprogressbar.md) |
| 0.43 | 1 | [Progress · antd](../ant-design-ant-design/antd-components-spin-indicator-progress-progress.md) |
| 0.43 | 1 | [EaseCurvePreview](../leboncoin-spark-web/spark-easecurvepreview.md) |
| 0.43 | 1 | [Thing](naive-ui-thing.md) |
| 0.43 | 1 | [LogLoader](naive-ui-logloader.md) |
| 0.43 | 1 | [PriceTag](../acme-storefront/fixture-installed-storefront-pricetag.md) |
| 0.43 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/progress/src/Circle.tsx`
- Read on 2026-12-04
- Fingerprint `70fb92447dab`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
