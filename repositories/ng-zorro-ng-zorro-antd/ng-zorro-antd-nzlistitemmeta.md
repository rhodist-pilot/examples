---
component: NG-ZORRO/ng-zorro-antd#components/list/list-item-meta.component.ts:NzListItemMeta
name: NzListItemMeta
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 67.55
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.4565
  resilience: 0
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/result/result.component.ts:NzResult
  - NG-ZORRO/ng-zorro-antd#components/menu/menu-group.component.ts:NzMenuGroup
  - NG-ZORRO/ng-zorro-antd#components/layout/layout.component.ts:NzLayout
  - leboncoin/spark-web#packages/components/src/popover/Popover.tsx:Popover
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-edge.component.ts:NzGraphEdge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 85d2c1e3fca1
---

# NzListItemMeta

[← all components](../../README.md) · 67.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzListItemMeta
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzListItemMeta"]{1.000, 0.800, 0.000, 0.440, 0.457, 0.938, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 46%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAvatar, nzTitle, nzDescription. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 65411 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Compressed bundle size | Performance | 39% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 11383 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 3 deep: 0 interactive, 5 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-list-item-meta
├─ nz-list-item-meta-avatar          when avatarStr is true
├─ nz-list-item-meta-avatar          when avatarTpl is true
├─ ng-content                        slot: nz-list-item-meta-avatar
└─ div                               when nzTitle is true or nzDescription is true or descriptionComponent is true or titleComponent is true
   ├─ nz-list-item-meta-title        when nzTitle is true and titleComponent is false
   ├─ nz-list-item-meta-description  when nzDescription is true and descriptionComponent is false
   ├─ ng-content                     slot: nz-list-item-meta-title
   └─ ng-content                     slot: nz-list-item-meta-description
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-list-item-meta** — Rhodist could not tell what kind of element \<nz-list-item-meta> is.
- (~) **nz-list-item-meta-avatar** — Rhodist could not tell what kind of element \<nz-list-item-meta-avatar> is.
- (~) **nz-list-item-meta-avatar** — Rhodist could not tell what kind of element \<nz-list-item-meta-avatar> is.
- (~) **nz-list-item-meta-title** — Rhodist could not tell what kind of element \<nz-list-item-meta-title> is.
- (~) **nz-list-item-meta-description** — Rhodist could not tell what kind of element \<nz-list-item-meta-description> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzListItemMeta
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzListItemMeta: [0.93, 0.50] radius: 8, color: #1a7f37
    NzResult: [0.82, 0.55]
    NzMenuGroup: [0.52, 0.57]
    NzLayout: [0.18, 0.64]
    Popover: [0.16, 0.90]
    NzGraphEdge: [0.12, 0.56]
    NzTreeNode: [0.10, 0.44]
    Pagination: [0.10, 0.71]
    Combobox +1 tied: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [NzResult](ng-zorro-antd-nzresult.md) |
| 0.21 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.24 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.25 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.25 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.25 | 1 | [NzTreeNode](ng-zorro-antd-nztreenode.md) |
| 0.25 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.26 | 2 | [Combobox](../leboncoin-spark-web/spark-ui-components-combobox.md), [Dropdown](../leboncoin-spark-web/spark-ui-components-dropdown.md) |
| 0.26 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.26 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.27 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-generic-avatargroup-avatargroup.md) |
| 0.27 | 1 | [Menu](../leboncoin-spark-web/spark-ui-components-menu.md) |
| 0.27 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.27 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.28 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.28 | 1 | [Carousel](../leboncoin-spark-web/spark-ui-components-carousel.md) |
| 0.28 | 1 | [Card](../leboncoin-spark-web/spark-ui-components-card.md) |
| 0.28 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.28 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.28 | 1 | [NzTreeView](ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.29 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.29 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.29 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.29 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.29 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.29 | 1 | [NzComment](ng-zorro-antd-nzcomment.md) |
| 0.30 | 11 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md), [NzFormSplit](ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.30 | 1 | [FloatingProvider](../tailwindlabs-headlessui/headlessui-react-floatingprovider.md) |
| 0.30 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/list/list-item-meta.component.ts`
- Read on 2026-12-02
- Fingerprint `85d2c1e3fca1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
