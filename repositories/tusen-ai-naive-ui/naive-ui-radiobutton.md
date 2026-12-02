---
component: tusen-ai/naive-ui#src/radio/src/RadioButton.tsx:RadioButton
name: RadioButton
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 68.65
dimensions:
  accessibility: 0.6923
  api-design: 1
  code-quality: 1
  composition: 0.8
  dependencies: 1
  documentation: 0.2
  i18n: null
  performance: 0.8182
  resilience: null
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
  - form-field-name
  - form-integration
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/radio/src/Radio.tsx:Radio
  - tusen-ai/naive-ui#src/typography/src/p.tsx:P
  - tusen-ai/naive-ui#src/input/src/WordCount.tsx:WordCount
  - tusen-ai/naive-ui#src/typography/src/blockquote.tsx:Blockquote
  - leboncoin/spark-web#packages/components/src/table/internal/TableSelectionCheckbox.tsx:TableSelectionCheckbox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3038cbf98940
---

# RadioButton

[← all components](../../README.md) · 68.7 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title RadioButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["RadioButton"]{0.692, 1.000, 1.000, 0.200, 0.000, 0.818, 1.000, 1.000, 0.800, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 · 1 could not be checked | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 20%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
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

3 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
label
├─ input  onFocus onBlur
└─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title RadioButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RadioButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Radio: [0.82, 0.46]
    P · naive-ui: [0.15, 0.10]
    WordCount: [0.14, 0.58]
    Blockquote · naive-ui: [0.14, 0.61]
    TableSelectionCheckbox: [0.12, 0.46]
    NzSegmentedItem: [0.10, 0.47]
    GradientText: [0.10, 0.16]
    NzSkeletonElementImage: [0.08, 0.79]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [Radio](naive-ui-radio.md) |
| 0.30 | 1 | [P · naive-ui](naive-ui-p.md) |
| 0.30 | 1 | [WordCount](naive-ui-wordcount.md) |
| 0.30 | 1 | [Blockquote · naive-ui](naive-ui-blockquote.md) |
| 0.31 | 1 | [TableSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableselectioncheckbox.md) |
| 0.31 | 1 | [NzSegmentedItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) |
| 0.31 | 1 | [GradientText](naive-ui-gradienttext.md) |
| 0.31 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.31 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.31 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.32 | 1 | [LogLine](naive-ui-logline.md) |
| 0.32 | 6 | [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote · docs](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P · docs](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.32 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.33 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.33 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.33 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.33 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.33 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.33 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.34 | 2 | [RatingDisplay.Count](../leboncoin-spark-web/spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](../leboncoin-spark-web/spark-ui-components-ratingdisplay-value.md) |
| 0.34 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.34 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.34 | 1 | [ColorIndicator](naive-ui-colorindicator.md) |
| 0.34 | 1 | [ContentView](../leboncoin-spark-ios/spark-contentview.md) |
| 0.34 | 1 | [SparkUIDivider](../leboncoin-spark-ios/spark-sparkuidivider.md) |
| 0.34 | 1 | [AvatarFallback](../radix-ui-primitives/radix-ui-react-avatar-avatarfallback.md) |
| 0.35 | 1 | [SegmentedGauge.Label](../leboncoin-spark-web/spark-ui-components-segmentedgauge-label.md) |
| 0.35 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.35 | 1 | [DatePicker](naive-ui-datepicker.md) |
| 0.35 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.35 | 1 | [DataTable](naive-ui-datatable.md) |
| 0.35 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/radio/src/RadioButton.tsx`
- Read on 2026-12-02
- Fingerprint `3038cbf98940`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
