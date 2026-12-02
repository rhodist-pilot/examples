---
component: NG-ZORRO/ng-zorro-antd#components/timeline/timeline-item.component.ts:NzTimelineItem
name: NzTimelineItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 71.6
dimensions:
  accessibility: null
  api-design: 0.85
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8754
  resilience: 0.25
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/list/src/ListItem.tsx:ListItem
  - tusen-ai/naive-ui#src/typography/src/li.tsx:Li
  - huntabyte/bits-ui#docs/src/lib/components/markdown/li.svelte:Li
  - NG-ZORRO/ng-zorro-antd#components/splitter/splitter-panel.component.ts:NzSplitterPanel
  - NG-ZORRO/ng-zorro-antd#components/menu/menu-group.component.ts:NzMenuGroup
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ebe25c0d4043
---

# NzTimelineItem

[← all components](../../README.md) · 71.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTimelineItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzTimelineItem"]{1.000, 0.850, 0.000, 0.400, 0.875, 0.938, 1.000, 0.250, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 85% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzPosition, nzColor, nzDot, nzLabel. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
li                conditionally
├─ div            when nzLabel is true
├─ div
├─ div
└─ div
   └─ ng-content  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTimelineItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTimelineItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ListItem: [0.82, 0.45]
    Li · naive-ui: [0.58, 0.48]
    Li · docs: [0.51, 0.10]
    NzSplitterPanel: [0.25, 0.53]
    NzMenuGroup: [0.16, 0.47]
    NzDescriptionsItem: [0.15, 0.59]
    NzOptionGroup: [0.11, 0.66]
    NzCardMeta: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [ListItem](../tusen-ai-naive-ui/naive-ui-listitem.md) |
| 0.21 | 1 | [Li · naive-ui](../tusen-ai-naive-ui/naive-ui-li.md) |
| 0.21 | 1 | [Li · docs](../huntabyte-bits-ui/docs-li.md) |
| 0.23 | 1 | [NzSplitterPanel](ng-zorro-antd-nzsplitterpanel.md) |
| 0.24 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.24 | 1 | [NzDescriptionsItem](ng-zorro-antd-nzdescriptionsitem.md) |
| 0.24 | 1 | [NzOptionGroup](ng-zorro-antd-nzoptiongroup.md) |
| 0.24 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.25 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.26 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.26 | 1 | [NzDropdownMenu](ng-zorro-antd-nzdropdownmenu.md) |
| 0.27 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.27 | 1 | [TooltipDemoCustom](../huntabyte-bits-ui/docs-tooltipdemocustom.md) |
| 0.27 | 1 | [NzListItemMetaDescription](ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.27 | 1 | [NzCardTab](ng-zorro-antd-nzcardtab.md) |
| 0.27 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.27 | 1 | [Pagination.Ellipsis](../leboncoin-spark-web/spark-ui-components-pagination-ellipsis.md) |
| 0.27 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.27 | 1 | [ScrollAreaScrollbarShared](../huntabyte-bits-ui/bits-ui-scrollareascrollbarshared.md) |
| 0.27 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.27 | 1 | [Breadcrumb.Separator](../ant-design-ant-design/antd-breadcrumb-separator.md) |
| 0.27 | 1 | [NzAutocompleteOptgroup](ng-zorro-antd-nzautocompleteoptgroup.md) |
| 0.28 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.28 | 1 | [ScrollingList.Item](../leboncoin-spark-web/spark-ui-components-scrollinglist-item.md) |
| 0.28 | 1 | [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.28 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.28 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.28 | 1 | [ScrollArea](../huntabyte-bits-ui/docs-scrollarea.md) |
| 0.28 | 1 | [NzImageGroup](ng-zorro-antd-nzimagegroup.md) |
| 0.28 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.28 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.28 | 1 | [Skeleton.Button](../ant-design-ant-design/antd-skeleton-button.md) |
| 0.28 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.28 | 1 | [Skeleton.Input](../ant-design-ant-design/antd-skeleton-input.md) |
| 0.28 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.28 | 1 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/timeline/timeline-item.component.ts`
- Read on 2026-12-02
- Fingerprint `ebe25c0d4043`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
