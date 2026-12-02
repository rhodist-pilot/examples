---
component: ant-design/ant-design#components/carousel/index.tsx:Carousel
name: Carousel
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 76.28
dimensions:
  accessibility: null
  api-design: 0.8455
  code-quality: 0.7731
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.3333
  security: 1
  testing: 0.84
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - lint-compliance
  - null-tolerance
  - simple-functions
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/progress/Circle.tsx:Circle
  - ant-design/ant-design#components/space/Addon.tsx:Space.Addon
  - tusen-ai/naive-ui#src/dropdown/src/DropdownMenu.tsx:DropdownMenu
  - ant-design/ant-design#components/spin/index.tsx:Spin
  - ant-design/ant-design#components/border-beam/BorderBeam.tsx:BorderBeam
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3c23f5f7972b
---

# Carousel

[← all components](../../README.md) · 76.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Carousel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Carousel"]{1.000, 0.846, 0.143, 0.840, 0.500, 0.773, 1.000, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 85% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 84% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 77% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: effect, style, prefixCls, rootClassName, id, slickGoTo, dotPosition, dotPlacement, children, dots, waitForAnimate, autoplay. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, boundary. |
| Input defaults | API Design | 27% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Lint violations | Code Quality | 40% | The component's code meets the organization's lint rules. | Fix the 4 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Complexity | Code Quality | 40% | No function in the component is too complex to follow. | The most complex function scores 22 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

4 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/carousel/index.tsx:51` | `no-unused-vars` | error | Parameter 'currentSlide' is declared but never used. Unused parameters should start with a '_'. |
| `components/carousel/index.tsx:51` | `no-unused-vars` | error | Parameter 'slideCount' is declared but never used. Unused parameters should start with a '_'. |
| `components/carousel/index.tsx:115` | `react/exhaustive-deps` | error | React Hook useImperativeHandle has an unnecessary dependency: slickRef.current. |
| `components/carousel/index.tsx:123` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'count' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ SlickCarousel
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SlickCarousel | `@ant-design/react-slick` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Carousel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Carousel: [0.93, 0.50] radius: 8, color: #1a7f37
    Circle: [0.82, 0.45]
    Space.Addon: [0.72, 0.46]
    DropdownMenu: [0.55, 0.10]
    Spin: [0.38, 0.60]
    BorderBeam: [0.23, 0.23]
    Space.Compact: [0.19, 0.40]
    Watermark · antd: [0.12, 0.28]
    NIconWrapper: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Circle](antd-circle.md) |
| 0.23 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.24 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.25 | 1 | [Spin](antd-spin.md) |
| 0.25 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.25 | 1 | [Space.Compact](antd-space-compact.md) |
| 0.26 | 1 | [Watermark · antd](antd-watermark.md) |
| 0.26 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.26 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.26 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.26 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.26 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.26 | 1 | [Button.Group](antd-button-group.md) |
| 0.27 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.27 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.27 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.27 | 1 | [Col](antd-col.md) |
| 0.27 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.27 | 1 | [Watermark · naive-ui](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.27 | 1 | [Result · naive-ui](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.27 | 1 | [Card.Grid](antd-card-grid.md) |
| 0.27 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.28 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.28 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.28 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.28 | 1 | [PurePanel](antd-components-message-purepanel-purepanel.md) |
| 0.28 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.28 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.28 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.28 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.28 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.28 | 1 | [Skeleton.Button](antd-skeleton-button.md) |
| 0.28 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.28 | 1 | [Result · antd](antd-result.md) |
| 0.28 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.28 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.29 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.29 | 1 | [Meta](antd-meta.md) |
| 0.29 | 1 | [Skeleton.Input](antd-skeleton-input.md) |
| 0.29 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |

## Where these numbers came from

- Source: `components/carousel/index.tsx`
- Read on 2026-12-02
- Fingerprint `3c23f5f7972b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
