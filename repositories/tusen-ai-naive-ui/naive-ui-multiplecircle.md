---
component: tusen-ai/naive-ui#src/progress/src/MultipleCircle.tsx:MultipleCircle
name: MultipleCircle
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 67.1
dimensions:
  accessibility: 0.8
  api-design: 0.7722
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.75
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semantic-elements
  - semver-compliance
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/progress/src/Circle.tsx:Circle
  - tusen-ai/naive-ui#src/progress/src/Line.tsx:Line
  - NG-ZORRO/ng-zorro-antd#components/alert/alert-marquee.component.ts:NzAlertMarquee
  - shoelace-style/webawesome#packages/webawesome/src/components/progress-ring/progress-ring.ts:WaProgressRing
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-panel/tab-panel.ts:WaTabPanel
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c7e65fbc1876
---

# MultipleCircle

[← all components](../../README.md) · 67.1 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title MultipleCircle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MultipleCircle"]{0.800, 1.000, 0.772, 0.143, 0.000, 0.500, 1.000, 1.000, 0.750, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 · 1 could not be checked | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 77% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, viewBoxWidth, percentage, strokeWidth, circleGap, showIndicator, fillColor, railColor, railStyle. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 56% | Every input declares its type. | Add types to every public input. Untyped: percentage, fillColor, railColor, railStyle. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 5 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div               role="none"
├─ div            aria-hidden="true"
│  └─ div
│     └─ svg
│        └─ defs
└─ div            conditionally rendered
   └─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **defs** — Rhodist could not tell what kind of element \<defs> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Progress](naive-ui-progress.md) | 63.1 |

## How it compares

```mermaid
quadrantChart
    title MultipleCircle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MultipleCircle: [0.93, 0.50] radius: 8, color: #1a7f37
    Circle: [0.82, 0.45]
    Line: [0.64, 0.42]
    NzAlertMarquee: [0.25, 0.90]
    WaProgressRing: [0.22, 0.67]
    WaTabPanel: [0.22, 0.71]
    Label.RequiredIndicator: [0.20, 0.74]
    DrawerContent: [0.19, 0.45]
    CollapseItem: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [Circle](naive-ui-circle.md) |
| 0.22 | 1 | [Line](naive-ui-line.md) |
| 0.31 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.32 | 1 | [WaProgressRing](../shoelace-style-webawesome/awesome-me-webawesome-waprogressring.md) |
| 0.32 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.32 | 1 | [Label.RequiredIndicator](../leboncoin-spark-web/spark-ui-components-label-requiredindicator.md) |
| 0.32 | 1 | [DrawerContent](naive-ui-drawercontent.md) |
| 0.35 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.35 | 1 | [Flex](naive-ui-flex.md) |
| 0.35 | 1 | [Space](naive-ui-space.md) |
| 0.35 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.35 | 1 | [Loading](naive-ui-loading.md) |
| 0.35 | 1 | [CascaderSubmenu](naive-ui-cascadersubmenu.md) |
| 0.36 | 1 | [Stackblitz](../huntabyte-bits-ui/docs-stackblitz.md) |
| 0.36 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.36 | 1 | [InternalBackdrop](../mui-base-ui/base-ui-react-internalbackdrop.md) |
| 0.36 | 1 | [MenuOptionContent](naive-ui-menuoptioncontent.md) |
| 0.36 | 1 | [Skeleton.Image](../ant-design-ant-design/antd-skeleton-image.md) |
| 0.36 | 1 | [Progress](naive-ui-progress.md) |
| 0.36 | 1 | [WaProgressBar](../shoelace-style-webawesome/awesome-me-webawesome-waprogressbar.md) |
| 0.36 | 1 | [WaTab](../shoelace-style-webawesome/awesome-me-webawesome-watab.md) |
| 0.36 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.36 | 1 | [PanelArrow](../ant-design-ant-design/antd-panelarrow.md) |
| 0.36 | 2 | [FloatingArrow · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingarrow.md), [FloatingArrow · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingarrow.md) |
| 0.36 | 1 | [Result](naive-ui-result.md) |
| 0.36 | 1 | [Skeleton](../leboncoin-spark-web/spark-ui-components-skeleton.md) |
| 0.36 | 3 | [AcademicCapIcon](../tailwindlabs-heroicons/heroicons-react-outline-esm-academiccapicon-academiccapicon.md), [DatabaseIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-databaseicon-databaseicon.md), [FingerPrintIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-fingerprinticon-fingerprinticon.md) |
| 0.36 | 10 | [ArchiveIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-archiveicon-archiveicon.md), [BriefcaseIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-briefcaseicon-briefcaseicon.md), [CameraIcon](../tailwindlabs-heroicons/heroicons-react-outline-esm-cameraicon-cameraicon.md), [ChartPieIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-chartpieicon-chartpieicon.md), [ChartPieIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-chartpieicon-chartpieicon.md), [ChatAlt2Icon](../tailwindlabs-heroicons/heroicons-react-solid-esm-chatalt2icon-chatalt2icon.md) and 4 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 10. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/progress/src/MultipleCircle.tsx`
- Read on 2026-12-02
- Fingerprint `c7e65fbc1876`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
