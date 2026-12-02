---
component: tusen-ai/naive-ui#src/log/src/LogLine.tsx:LogLine
name: LogLine
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 70.18
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8182
  resilience: 1
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - no-direct-markup
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/codebox/highlight.component.ts:NzHighlight
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementInput
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementAvatar
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementButton
  - tusen-ai/naive-ui#src/typography/src/p.tsx:P
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 27325103400c
---

# LogLine

[← all components](../../README.md) · 70.2 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title LogLine
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["LogLine"]{1.000, 1.000, 0.143, 0.000, 0.818, 1.000, 1.000, 1.000, 0.750, 0.333, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: line. |
| Markup written around the framework | Security | 0% | The component writes content through its framework, never straight into the render tree. | Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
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
pre
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title LogLine
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    LogLine: [0.93, 0.50] radius: 8, color: #1a7f37
    NzHighlight: [0.82, 0.26]
    NzSkeletonElementInput: [0.56, 0.75]
    NzSkeletonElementAvatar +1 tied: [0.34, 0.75]
    P · naive-ui: [0.23, 0.10]
    Blockquote · naive-ui: [0.19, 0.55]
    A11YLabel: [0.09, 0.90]
    Label +1 tied: [0.09, 0.69]
    NzSkeletonElementImage: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.07 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.10 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.11 | 1 | [P · naive-ui](naive-ui-p.md) |
| 0.11 | 1 | [Blockquote · naive-ui](naive-ui-blockquote.md) |
| 0.13 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.13 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.13 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.13 | 1 | [GradientText](naive-ui-gradienttext.md) |
| 0.14 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.14 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.15 | 1 | [WordCount](naive-ui-wordcount.md) |
| 0.15 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.16 | 1 | [AvatarFallback](../radix-ui-primitives/radix-ui-react-avatar-avatarfallback.md) |
| 0.16 | 6 | [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote · docs](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P · docs](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.18 | 1 | [RadioGroup.Radio](../leboncoin-spark-web/spark-ui-components-radiogroup-radio.md) |
| 0.19 | 2 | [DialogDescription](../radix-ui-primitives/radix-ui-react-dialog-dialogdescription.md), [PopoverDescription](../radix-ui-primitives/radix-ui-react-popover-popoverdescription.md) |
| 0.19 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.19 | 1 | [SlotMachineNumber](naive-ui-slotmachinenumber.md) |
| 0.19 | 2 | [SliderRange](../radix-ui-primitives/radix-ui-react-slider-sliderrange.md), [SliderTrack](../radix-ui-primitives/radix-ui-react-slider-slidertrack.md) |
| 0.19 | 2 | [RatingDisplay.Count](../leboncoin-spark-web/spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](../leboncoin-spark-web/spark-ui-components-ratingdisplay-value.md) |
| 0.20 | 1 | [FormFieldMessage](../leboncoin-spark-web/spark-ui-components-formfieldmessage.md) |
| 0.20 | 1 | [Checkbox](../leboncoin-spark-web/spark-ui-components-checkbox.md) |
| 0.20 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.20 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.20 | 1 | [TextComposable](../leboncoin-spark-android/spark-catalog-textcomposable.md) |
| 0.20 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/log/src/LogLine.tsx`
- Read on 2026-12-02
- Fingerprint `27325103400c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
