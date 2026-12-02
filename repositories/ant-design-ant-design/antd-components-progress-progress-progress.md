---
component: ant-design/ant-design#components/progress/progress.tsx:Progress
name: Progress
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 74.49
dimensions:
  accessibility: 0.8
  api-design: 0.7
  code-quality: 0.5887
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.3077
  security: 1
  testing: 0.84
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - lint-compliance
  - null-tolerance
  - semantic-elements
  - simple-functions
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/spin/index.tsx:Spin
  - ant-design/ant-design#components/watermark/index.tsx:Watermark
  - ant-design/ant-design#components/carousel/index.tsx:Carousel
  - ant-design/ant-design#components/avatar/AvatarGroup.tsx:Avatar.Group
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUploadButton.kt:FileUploadButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 25239ab959ea
---

# Progress

[← all components](../../README.md) · 74.5 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Progress
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Progress"]{0.800, 1.000, 0.700, 0.143, 0.840, 0.500, 0.589, 1.000, 1.000, 0.308, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 · 1 could not be checked | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 70% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 84% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 8 | 59%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 31%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 26 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, classNames, styles, type, percent, format, status, showInfo, strokeWidth, strokeLinecap, strokeColor, trailColor, railColor, width, success, style, gapDegree, gapPlacement, gapPosition, size, steps, percentPosition, children, rounding. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 39 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Lint violations | Code Quality | 10% | The component's code meets the organization's lint rules. | Fix the 6 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 31% | Every optional input can be left out without breaking the component. | Add defensive access for the 18 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

6 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/progress/progress.tsx:126` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'strokeColorNotArray' |
| `components/progress/progress.tsx:134` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: strokeColor |
| `components/progress/progress.tsx:137` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'props' |
| `components/progress/progress.tsx:192` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'props' |
| `components/progress/progress.tsx:225` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: percentNumber |
| `components/progress/progress.tsx:225` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: type |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  text from prop  ·  role="progressbar"  ·  aria-valuenow="(dynamic)"  ·  aria-valuemin="0"  ·  aria-valuemax="100"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Progress
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Progress: [0.93, 0.50] radius: 8, color: #1a7f37
    Spin: [0.82, 0.71]
    Watermark: [0.59, 0.29]
    Carousel: [0.28, 0.58]
    Avatar.Group: [0.18, 0.44]
    FileUploadButton: [0.14, 0.66]
    Illustration: [0.12, 0.90]
    BackTop: [0.08, 0.44]
    InputNumber: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [Spin](antd-spin.md) |
| 0.35 | 1 | [Watermark](antd-watermark.md) |
| 0.37 | 1 | [Carousel](antd-carousel.md) |
| 0.38 | 1 | [Avatar.Group](antd-avatar-group.md) |
| 0.38 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.38 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.38 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.38 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.39 | 1 | [Collapse](antd-collapse.md) |
| 0.39 | 5 | [DismissibleDrawerSheet](../leboncoin-spark-android/spark-dismissibledrawersheet.md), [ModalDrawerSheet](../leboncoin-spark-android/spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](../leboncoin-spark-android/spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](../leboncoin-spark-android/spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](../leboncoin-spark-android/spark-sparkpermanentdrawersheet.md) |
| 0.39 | 1 | [Space](antd-space.md) |
| 0.39 | 1 | [Divider](antd-divider.md) |
| 0.40 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.40 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.40 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.40 | 1 | [Segmented](antd-segmented.md) |
| 0.40 | 1 | [Vertical](../leboncoin-spark-android/spark-vertical.md) |
| 0.40 | 1 | [SparkUserAvatar](../leboncoin-spark-android/spark-sparkuseravatar.md) |
| 0.40 | 2 | [ListItem](../leboncoin-spark-android/spark-listitem.md), [SparkListItem](../leboncoin-spark-android/spark-sparklistitem.md) |
| 0.40 | 1 | [Circular](../leboncoin-spark-android/spark-circular.md) |
| 0.41 | 1 | [WaProgressBar](../shoelace-style-webawesome/awesome-me-webawesome-waprogressbar.md) |
| 0.41 | 1 | [Element](antd-element.md) |
| 0.41 | 1 | [PurePanel](antd-components-notification-purepanel-purepanel.md) |
| 0.41 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.41 | 1 | [Tag](antd-tag.md) |
| 0.41 | 1 | [Badge · spark](../leboncoin-spark-android/spark-badge.md) |
| 0.41 | 1 | [Horizontal](../leboncoin-spark-android/spark-horizontal.md) |
| 0.41 | 1 | [Badge · antd](antd-badge.md) |
| 0.41 | 1 | [Button](../leboncoin-spark-android/spark-com-adevinta-spark-components-fileupload-fileupload-49784061-button.md) |
| 0.42 | 1 | [TabGroup](../leboncoin-spark-android/spark-tabgroup.md) |
| 0.42 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.42 | 1 | [Indicator](antd-indicator.md) |
| 0.42 | 1 | [PermanentDrawerSheet](../leboncoin-spark-android/spark-permanentdrawersheet.md) |
| 0.42 | 1 | [ConfiguredCard](../leboncoin-spark-android/spark-catalog-configuredcard.md) |
| 0.42 | 1 | [BorderBeam](antd-borderbeam.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/progress/progress.tsx`
- Read on 2026-12-02
- Fingerprint `25239ab959ea`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
