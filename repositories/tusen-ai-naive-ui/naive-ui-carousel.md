---
component: tusen-ai/naive-ui#src/carousel/src/Carousel.tsx:Carousel
name: Carousel
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 56.14
dimensions:
  accessibility: null
  api-design: 0.6606
  code-quality: 0.5833
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.88
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - small-files
  - ssr-compatibility
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/badge/src/Badge.tsx:Badge
  - tusen-ai/naive-ui#src/progress/src/Progress.tsx:Progress
  - tusen-ai/naive-ui#src/slider/src/Slider.tsx:Slider
  - tusen-ai/naive-ui#src/qr-code/src/QrCode.tsx:QrCode
  - tusen-ai/naive-ui#src/grid/src/Grid.tsx:Grid
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b3070a3b6618
---

# Carousel

[← all components](../../README.md) · 56.1 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Carousel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Carousel"]{1.000, 0.661, 0.143, 0.000, 0.500, 0.583, 1.000, 0.880, 0.375, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 66%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 58%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 88% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 25 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultIndex, currentIndex, showArrow, dotType, dotPlacement, slidesPerView, spaceBetween, centeredSlides, direction, autoplay, interval, loop, effect, showDots, trigger, transitionStyle, transitionProps, draggable, prevSlideStyle, nextSlideStyle, touchable, mousewheel, keyboard, onUpdate:currentIndex, onUpdateCurrentIndex. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 138 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1016 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Typed inputs | API Design | 52% | Every input declares its type. | Add types to every public input. Untyped: dotType, dotPlacement, slidesPerView, direction, effect, trigger, transitionStyle, transitionProps, prevSlideStyle, nextSlideStyle, onUpdate:currentIndex, onUpdateCurrentIndex. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 49% | Raw bundle is 62259 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ VResizeObserver
├─ dotsSlot         conditionally rendered
└─ arrowSlot        conditionally rendered
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **dotsSlot** — Rhodist could not tell what kind of element \<dotsSlot> is.
- (~) **arrowSlot** — Rhodist could not tell what kind of element \<arrowSlot> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| VResizeObserver | `vueuc` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Carousel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Carousel: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge: [0.82, 0.85]
    Progress: [0.33, 0.77]
    Slider: [0.18, 0.41]
    QrCode: [0.14, 0.80]
    Grid: [0.12, 0.75]
    MessageProvider: [0.12, 0.90]
    Spin: [0.09, 0.87]
    QRCodeCanvas: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [Badge](naive-ui-badge.md) |
| 0.32 | 1 | [Progress](naive-ui-progress.md) |
| 0.33 | 1 | [Slider](naive-ui-slider.md) |
| 0.33 | 1 | [QrCode](naive-ui-qrcode.md) |
| 0.33 | 1 | [Grid](naive-ui-grid.md) |
| 0.33 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.33 | 1 | [Spin](naive-ui-spin.md) |
| 0.33 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.33 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.33 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.33 | 1 | [Affix](naive-ui-affix.md) |
| 0.33 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.34 | 1 | [Transfer](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.34 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.35 | 1 | [Rate](naive-ui-rate.md) |
| 0.35 | 1 | [Pagination](naive-ui-pagination.md) |
| 0.35 | 1 | [VirtualList](naive-ui-virtuallist.md) |
| 0.35 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.35 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.35 | 1 | [Steps](naive-ui-steps.md) |
| 0.35 | 1 | [RadioGroup](naive-ui-radiogroup.md) |
| 0.35 | 1 | [GridItem](naive-ui-griditem.md) |
| 0.35 | 1 | [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.35 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.36 | 1 | [ColorInput](naive-ui-colorinput.md) |
| 0.36 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.36 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.36 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.36 | 1 | [InputOtp](naive-ui-inputotp.md) |
| 0.36 | 1 | [Split](naive-ui-split.md) |
| 0.36 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.36 | 1 | [Tabs](naive-ui-tabs.md) |
| 0.36 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.36 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.36 | 1 | [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.36 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.36 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.37 | 1 | [Collapse](naive-ui-collapse.md) |
| 0.37 | 1 | [Log](naive-ui-log.md) |
| 0.37 | 1 | [Col](naive-ui-col.md) |

## Where these numbers came from

- Source: `src/carousel/src/Carousel.tsx`
- Read on 2026-12-02
- Fingerprint `b3070a3b6618`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
