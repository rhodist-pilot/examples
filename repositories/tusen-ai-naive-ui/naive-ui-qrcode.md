---
component: tusen-ai/naive-ui#src/qr-code/src/QrCode.tsx:QrCode
name: QrCode
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 63.83
dimensions:
  accessibility: 0.4615
  api-design: 0.9436
  code-quality: 0.7664
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - image-name
  - input-documentation
  - semantic-elements
  - semver-compliance
  - simple-functions
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/badge/src/Badge.tsx:Badge
  - tusen-ai/naive-ui#src/progress/src/Progress.tsx:Progress
  - tusen-ai/naive-ui#src/dynamic-input/src/PairPreset.tsx:PairPreset
  - tusen-ai/naive-ui#src/dynamic-input/src/InputPreset.tsx:InputPreset
  - tusen-ai/naive-ui#src/result/src/Result.tsx:Result
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: aa966d64cfb8
---

# QrCode

[← all components](../../README.md) · 63.8 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title QrCode
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["QrCode"]{0.462, 1.000, 0.944, 0.143, 0.000, 0.500, 0.766, 1.000, 1.000, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 4 · 1 could not be checked | 46%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 94% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 77% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, color, backgroundColor, iconSrc, iconSize, iconBackgroundColor, iconBorderRadius, size, padding, errorCorrectionLevel, type. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 10% | No function in the component is too complex to follow. | The most complex function scores 28 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 57679 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ canvas  conditionally rendered
└─ svg     conditionally rendered  ·  role="img"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **canvas** — Rhodist could not tell what kind of element \<canvas> is.
- (!) **svg** — Image with no alternative text.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title QrCode
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    QrCode: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge: [0.82, 0.57]
    Progress: [0.54, 0.45]
    PairPreset: [0.50, 0.41]
    InputPreset: [0.50, 0.45]
    Result: [0.31, 0.54]
    PanelHeader: [0.25, 0.48]
    Spin: [0.23, 0.61]
    NIconWrapper: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [Badge](naive-ui-badge.md) |
| 0.23 | 1 | [Progress](naive-ui-progress.md) |
| 0.23 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.23 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.23 | 1 | [Result](naive-ui-result.md) |
| 0.24 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.24 | 1 | [Spin](naive-ui-spin.md) |
| 0.24 | 1 | [NIconWrapper](naive-ui-niconwrapper.md) |
| 0.24 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.25 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.25 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.25 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.25 | 1 | [TimelineItem](naive-ui-timelineitem.md) |
| 0.25 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.26 | 1 | [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.26 | 1 | [Affix](naive-ui-affix.md) |
| 0.26 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.26 | 1 | [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.26 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.26 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.27 | 1 | [CascaderSubmenu](naive-ui-cascadersubmenu.md) |
| 0.27 | 1 | [TransferFilter](naive-ui-src-transfer-src-transferfilter-transferfilter.md) |
| 0.28 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.28 | 1 | [Statistic](naive-ui-statistic.md) |
| 0.28 | 1 | [Row](naive-ui-row.md) |
| 0.28 | 1 | [Step](naive-ui-step.md) |
| 0.28 | 1 | [Col](naive-ui-col.md) |
| 0.29 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.29 | 1 | [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.29 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.29 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.29 | 1 | [LogLoader](naive-ui-logloader.md) |
| 0.29 | 1 | [PageHeader](naive-ui-pageheader.md) |
| 0.29 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.29 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.30 | 1 | [Grid](naive-ui-grid.md) |
| 0.30 | 1 | [GridItem](naive-ui-griditem.md) |
| 0.30 | 1 | [Time](naive-ui-time.md) |
| 0.30 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.30 | 1 | [ColorInput](naive-ui-colorinput.md) |

## Where these numbers came from

- Source: `src/qr-code/src/QrCode.tsx`
- Read on 2026-12-02
- Fingerprint `aa966d64cfb8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
