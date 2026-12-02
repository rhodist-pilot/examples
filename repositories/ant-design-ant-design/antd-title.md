---
component: ant-design/ant-design#components/skeleton/Title.tsx:Title
name: Title
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 75.26
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8456
  resilience: 0
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/skeleton/Paragraph.tsx:Paragraph
  - huntabyte/bits-ui#docs/src/lib/components/ui/alert/alert-title.svelte:AlertTitle
  - huntabyte/bits-ui#docs/src/lib/components/markdown/h1.svelte:H1
  - huntabyte/bits-ui#docs/src/lib/components/markdown/h2.svelte:H2
  - huntabyte/bits-ui#docs/src/lib/components/markdown/h3.svelte:H3
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d7c8b58acf56
---

# Title

[← all components](../../README.md) · 75.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Title
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Title"]{1.000, 0.600, 0.143, 0.880, 0.846, 1.000, 1.000, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, width. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
h3  1 styles
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Title
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Title: [0.93, 0.50] radius: 8, color: #1a7f37
    Paragraph: [0.82, 0.55]
    AlertTitle +7 tied: [0.69, 0.10]
    RenderBlock: [0.66, 0.24]
    PurePanel: [0.24, 0.38]
    Menu.Divider: [0.18, 0.47]
    Line: [0.14, 0.39]
    BorderBeamEffect: [0.13, 0.45]
    Spacer: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [Paragraph](antd-paragraph.md) |
| 0.26 | 8 | [AlertTitle](../huntabyte-bits-ui/docs-alerttitle.md), [H1](../huntabyte-bits-ui/docs-h1.md), [H2](../huntabyte-bits-ui/docs-h2.md), [H3](../huntabyte-bits-ui/docs-h3.md), [H4](../huntabyte-bits-ui/docs-h4.md), [H5](../huntabyte-bits-ui/docs-h5.md) and 2 more |
| 0.26 | 1 | [RenderBlock](../react-component-table/rc-component-table-renderblock.md) |
| 0.28 | 1 | [PurePanel](antd-components-popconfirm-purepanel-purepanel.md) |
| 0.28 | 1 | [Menu.Divider](antd-menu-divider.md) |
| 0.28 | 1 | [Line](antd-line.md) |
| 0.28 | 1 | [BorderBeamEffect](antd-borderbeameffect.md) |
| 0.28 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.28 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.29 | 1 | [DefaultLoadingIcon](antd-defaultloadingicon.md) |
| 0.29 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.29 | 1 | [Meter.Track](../leboncoin-spark-web/spark-ui-components-meter-track.md) |
| 0.29 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.29 | 1 | [NzListItemMetaTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetatitle.md) |
| 0.29 | 1 | [AccordionHeader](../radix-ui-primitives/radix-ui-react-accordion-accordionheader.md) |
| 0.29 | 1 | [Steps](antd-components-progress-steps-steps.md) |
| 0.30 | 1 | [ConfirmDialogWrapper](antd-confirmdialogwrapper.md) |
| 0.30 | 1 | [FileUploadPreviewWebViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewwebviewer.md) |
| 0.30 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.30 | 1 | [Blueprint](../huntabyte-bits-ui/docs-blueprint.md) |
| 0.30 | 1 | [Img](../huntabyte-bits-ui/docs-img.md) |
| 0.31 | 1 | [Image.PreviewGroup](antd-image-previewgroup.md) |
| 0.31 | 1 | [DropdownGroupHeader](../tusen-ai-naive-ui/naive-ui-dropdowngroupheader.md) |
| 0.31 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.31 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.31 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.31 | 2 | [CustomItemsDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-customitemsdropdown.md), [CustomItemsDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-customitemsdropdown.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/skeleton/Title.tsx`
- Read on 2026-12-02
- Fingerprint `d7c8b58acf56`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
