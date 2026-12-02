---
component: tusen-ai/naive-ui#src/watermark/src/Watermark.tsx:Watermark
name: Watermark
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 66.24
dimensions:
  accessibility: null
  api-design: 0.8086
  code-quality: 0.8421
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.7703
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - ssr-compatibility
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/message/src/MessageProvider.tsx:MessageProvider
  - tusen-ai/naive-ui#src/spin/src/Spin.tsx:Spin
  - tusen-ai/naive-ui#src/badge/src/Badge.tsx:Badge
  - tusen-ai/naive-ui#src/affix/src/Affix.tsx:Affix
  - tusen-ai/naive-ui#src/steps/src/Step.tsx:Step
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a10406bb5bb0
---

# Watermark

[← all components](../../README.md) · 66.2 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Watermark
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Watermark"]{1.000, 0.809, 0.143, 0.000, 0.770, 0.842, 1.000, 1.000, 0.625, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 81% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 77% |
| Code Quality | 0.08 | 70% | 7 of 8 | 84% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 27 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: debug, cross, fullscreen, width, height, zIndex, xGap, yGap, yOffset, xOffset, rotate, textAlign, image, imageOpacity, imageHeight, imageWidth, content, selectable, fontSize, fontFamily, fontStyle, fontVariant, fontWeight, fontColor, fontStretch, lineHeight, globalRotate. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 32 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Watermark
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Watermark: [0.93, 0.50] radius: 8, color: #1a7f37
    MessageProvider: [0.82, 0.45]
    Spin: [0.69, 0.52]
    Badge: [0.28, 0.46]
    Affix: [0.26, 0.46]
    Step: [0.25, 0.52]
    NIconWrapper: [0.23, 0.71]
    GridItem: [0.12, 0.59]
    NzSliderTrack: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.14 | 1 | [Spin](naive-ui-spin.md) |
| 0.19 | 1 | [Badge](naive-ui-badge.md) |
| 0.19 | 1 | [Affix](naive-ui-affix.md) |
| 0.19 | 1 | [Step](naive-ui-step.md) |
| 0.20 | 1 | [NIconWrapper](naive-ui-niconwrapper.md) |
| 0.21 | 1 | [GridItem](naive-ui-griditem.md) |
| 0.22 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.22 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.22 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.22 | 1 | [Progress](naive-ui-progress.md) |
| 0.24 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.24 | 1 | [WaMutationObserver](../shoelace-style-webawesome/awesome-me-webawesome-wamutationobserver.md) |
| 0.24 | 1 | [Row](naive-ui-row.md) |
| 0.25 | 1 | [LayoutFooter](naive-ui-layoutfooter.md) |
| 0.25 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.25 | 1 | [Code](naive-ui-code.md) |
| 0.25 | 1 | [SparkAdaptiveUIStackView](../leboncoin-spark-ios/spark-sparkadaptiveuistackview.md) |
| 0.25 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.26 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.26 | 1 | [QrCode](naive-ui-qrcode.md) |
| 0.26 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.27 | 1 | [Grid](naive-ui-grid.md) |
| 0.27 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.27 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.28 | 1 | [Time](naive-ui-time.md) |
| 0.28 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.28 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.28 | 1 | [Col](naive-ui-col.md) |
| 0.28 | 1 | [Highlight](naive-ui-highlight.md) |
| 0.29 | 1 | [Result](naive-ui-result.md) |
| 0.29 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.29 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.29 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.29 | 1 | [Steps](naive-ui-steps.md) |
| 0.29 | 1 | [NumberAnimation](naive-ui-numberanimation.md) |
| 0.29 | 1 | [ConfigProvider](naive-ui-configprovider.md) |
| 0.29 | 1 | [Space](naive-ui-space.md) |
| 0.29 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.29 | 1 | [Skeleton](naive-ui-skeleton.md) |

## Where these numbers came from

- Source: `src/watermark/src/Watermark.tsx`
- Read on 2026-12-02
- Fingerprint `a10406bb5bb0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
