---
component: tusen-ai/naive-ui#src/steps/src/Step.tsx:Step
name: Step
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 66.3
dimensions:
  accessibility: null
  api-design: 0.88
  code-quality: 0.9125
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.8
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 10
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/icon-wrapper/src/IconWrapper.tsx:NIconWrapper
  - tusen-ai/naive-ui#src/legacy-grid/src/Row.tsx:Row
  - tusen-ai/naive-ui#src/message/src/MessageProvider.tsx:MessageProvider
  - tusen-ai/naive-ui#src/timeline/src/Timeline.tsx:Timeline
  - tusen-ai/naive-ui#src/layout/src/LayoutFooter.tsx:LayoutFooter
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 24cb3ee0a0fb
---

# Step

[← all components](../../README.md) · 66.3 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Step
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Step"]{1.000, 0.880, 0.143, 0.000, 0.500, 0.912, 1.000, 0.800, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 88% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 91% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 80% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: status, title, description, disabled, internalIndex. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump; slot 'icon' was added shipped as a patch bump; slot 'title' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 65% | No function in the component is too complex to follow. | The most complex function scores 17 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 21% | Raw bundle is 39774 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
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
    title Step
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Step: [0.93, 0.50] radius: 8, color: #1a7f37
    NIconWrapper: [0.82, 0.72]
    Row: [0.60, 0.62]
    MessageProvider: [0.59, 0.50]
    Timeline: [0.44, 0.57]
    LayoutFooter: [0.19, 0.64]
    TabPane: [0.14, 0.10]
    Affix: [0.11, 0.25]
    InputGroupLabel: [0.08, 0.15]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [NIconWrapper](naive-ui-niconwrapper.md) |
| 0.13 | 1 | [Row](naive-ui-row.md) |
| 0.13 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.15 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.18 | 1 | [LayoutFooter](naive-ui-layoutfooter.md) |
| 0.18 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.18 | 1 | [Affix](naive-ui-affix.md) |
| 0.19 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.19 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.19 | 4 | [A](naive-ui-a.md), [InputGroup](naive-ui-inputgroup.md), [LayoutHeader](naive-ui-layoutheader.md), [UploadDragger](naive-ui-uploaddragger.md) |
| 0.20 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.21 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.21 | 1 | [Tabs](../acme-design-system/fixture-feature-vue-compound-tabs.md) |
| 0.21 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.21 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.21 | 1 | [GridItem](naive-ui-griditem.md) |
| 0.21 | 1 | [ColorIndicator](naive-ui-colorindicator.md) |
| 0.21 | 1 | [DropdownDivider](naive-ui-dropdowndivider.md) |
| 0.22 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.22 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.22 | 1 | [Spin](naive-ui-spin.md) |
| 0.22 | 1 | [Clear](naive-ui-clear.md) |
| 0.22 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.22 | 1 | [FooterCol](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footercol.md) |
| 0.22 | 1 | [UploadFileList](naive-ui-uploadfilelist.md) |
| 0.22 | 1 | [WaMutationObserver](../shoelace-style-webawesome/awesome-me-webawesome-wamutationobserver.md) |
| 0.22 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.22 | 1 | [Col](naive-ui-col.md) |
| 0.22 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.23 | 1 | [Wave](naive-ui-wave.md) |
| 0.23 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.23 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.23 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.23 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.23 | 1 | [Result](naive-ui-result.md) |
| 0.23 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/steps/src/Step.tsx`
- Read on 2026-12-02
- Fingerprint `24cb3ee0a0fb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
