---
component: tusen-ai/naive-ui#src/radio/src/Radio.tsx:Radio
name: Radio
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 67.55
dimensions:
  accessibility: 0.6923
  api-design: 1
  code-quality: 1
  composition: 0.6
  dependencies: 1
  documentation: 0.2
  i18n: null
  performance: 0.8172
  resilience: null
  security: 1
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
  - form-field-name
  - form-integration
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/radio/src/RadioButton.tsx:RadioButton
  - leboncoin/spark-web#packages/components/src/table/internal/TableSelectionCheckbox.tsx:TableSelectionCheckbox
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementImage
  - NG-ZORRO/ng-zorro-antd#components/segmented/segmented-item.component.ts:NzSegmentedItem
  - tusen-ai/naive-ui#src/input/src/WordCount.tsx:WordCount
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 97c33f1f2c26
---

# Radio

[← all components](../../README.md) · 67.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Radio
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Radio"]{0.692, 1.000, 1.000, 0.200, 0.000, 0.817, 1.000, 1.000, 0.600, 0.333, 1.000}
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
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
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

5 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
label
├─ div
│  ├─ div
│  └─ input        onFocus onBlur
└─ $slots.default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.
- (~) **$slots.default** — Rhodist could not tell what kind of element <$slots.default> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Radio
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Radio: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButton: [0.82, 0.55]
    TableSelectionCheckbox: [0.25, 0.50]
    NzSkeletonElementImage: [0.23, 0.90]
    NzSegmentedItem: [0.17, 0.51]
    WordCount: [0.16, 0.64]
    LogLoader: [0.09, 0.15]
    NzHighlight: [0.08, 0.29]
    Switch: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [RadioButton](naive-ui-radiobutton.md) |
| 0.28 | 1 | [TableSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableselectioncheckbox.md) |
| 0.29 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.30 | 1 | [NzSegmentedItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) |
| 0.30 | 1 | [WordCount](naive-ui-wordcount.md) |
| 0.32 | 1 | [LogLoader](naive-ui-logloader.md) |
| 0.32 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.32 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.32 | 1 | [DataTable](naive-ui-datatable.md) |
| 0.32 | 1 | [Datetimerange](naive-ui-datetimerange.md) |
| 0.32 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.33 | 1 | [Month](naive-ui-month.md) |
| 0.33 | 1 | [DatePicker](naive-ui-datepicker.md) |
| 0.33 | 1 | [LogLine](naive-ui-logline.md) |
| 0.33 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.33 | 1 | [Monthrange](naive-ui-monthrange.md) |
| 0.33 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.33 | 1 | [UIControlStateLabel](../leboncoin-spark-ios/spark-uicontrolstatelabel.md) |
| 0.33 | 1 | [P](naive-ui-p.md) |
| 0.33 | 1 | [Datetime](naive-ui-datetime.md) |
| 0.34 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.34 | 1 | [Blockquote](naive-ui-blockquote.md) |
| 0.34 | 1 | [RovingFocusGroupItem](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) |
| 0.34 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.34 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.34 | 1 | [ContextMenuTrigger](../radix-ui-primitives/radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.34 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.34 | 1 | [Date](naive-ui-date.md) |
| 0.34 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.34 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.34 | 1 | [Daterange](naive-ui-daterange.md) |
| 0.34 | 1 | [GradientText](naive-ui-gradienttext.md) |
| 0.34 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.34 | 1 | [NzStatisticContentValue](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.35 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.35 | 1 | [SegmentedGauge.Label](../leboncoin-spark-web/spark-ui-components-segmentedgauge-label.md) |
| 0.35 | 1 | [Home](../tailwindlabs-headlessui/playground-react-page-examples-switch-switch-with-pure-tailwind-50fa8f3c-home.md) |
| 0.35 | 1 | [SliderThumbTrigger](../radix-ui-primitives/radix-ui-react-slider-sliderthumbtrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/radio/src/Radio.tsx`
- Read on 2026-12-02
- Fingerprint `97c33f1f2c26`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
