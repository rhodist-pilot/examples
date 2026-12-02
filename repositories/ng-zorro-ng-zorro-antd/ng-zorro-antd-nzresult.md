---
component: NG-ZORRO/ng-zorro-antd#components/result/result.component.ts:NzResult
name: NzResult
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 69.37
dimensions:
  accessibility: null
  api-design: 0.84
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.3298
  resilience: 0.2
  security: 1
  testing: 0.4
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
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta.component.ts:NzListItemMeta
  - NG-ZORRO/ng-zorro-antd#components/menu/menu-group.component.ts:NzMenuGroup
  - leboncoin/spark-web#packages/components/src/popover/Popover.tsx:Popover
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-edge.component.ts:NzGraphEdge
  - leboncoin/spark-web#packages/components/src/combobox/Combobox.tsx:Combobox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 251f9cc774e2
---

# NzResult

[← all components](../../README.md) · 69.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzResult
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzResult"]{1.000, 0.840, 0.000, 0.400, 0.330, 0.938, 1.000, 1.000, 0.200, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 84% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 20%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzIcon, nzTitle, nzSubTitle, nzExtra, nzStatus. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 87912 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 23819 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

15 elements, nested 4 deep: 0 interactive, 11 shown only under a condition, and 5 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-result
├─ div
│  ├─ nz-icon                 when icon is true
│  ├─ ng-content              slot: nz-result-icon  ·  when icon is false
│  │  └─ nz-icon
│  ├─ nz-result-not-found     when nzStatus is '404'
│  ├─ nz-result-server-error  when nzStatus is not '404' and nzStatus is '500'
│  └─ nz-result-unauthorized  when nzStatus is not '404' and nzStatus is not '500' and nzStatus is '403'
├─ div                        text from i18n  ·  when nzTitle is true
├─ ng-content                 slot: div[nz-result-title]  ·  when nzTitle is false
├─ div                        text from i18n  ·  when nzSubTitle is true
├─ ng-content                 slot: div[nz-result-subtitle]  ·  when nzSubTitle is false
├─ ng-content                 slot: nz-result-content, [nz-result-content]
├─ div                        text from i18n  ·  when nzExtra is true
└─ ng-content                 slot: div[nz-result-extra]  ·  when nzExtra is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-result** — Rhodist could not tell what kind of element \<nz-result> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-result-not-found** — Rhodist could not tell what kind of element \<nz-result-not-found> is.
- (~) **nz-result-server-error** — Rhodist could not tell what kind of element \<nz-result-server-error> is.
- (~) **nz-result-unauthorized** — Rhodist could not tell what kind of element \<nz-result-unauthorized> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzResult
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzResult: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemMeta: [0.82, 0.45]
    NzMenuGroup: [0.23, 0.52]
    Popover: [0.21, 0.90]
    NzGraphEdge: [0.19, 0.52]
    Combobox +1 tied: [0.13, 0.53]
    Pagination: [0.11, 0.68]
    NzList: [0.09, 0.42]
    NzListItem: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.29 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.30 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.30 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.31 | 2 | [Combobox](../leboncoin-spark-web/spark-ui-components-combobox.md), [Dropdown](../leboncoin-spark-web/spark-ui-components-dropdown.md) |
| 0.32 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.32 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.32 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.32 | 1 | [NzTreeNode](ng-zorro-antd-nztreenode.md) |
| 0.32 | 1 | [Menu · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-menu.md) |
| 0.33 | 1 | [Carousel](../leboncoin-spark-web/spark-ui-components-carousel.md) |
| 0.33 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.33 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.33 | 1 | [NzComment](ng-zorro-antd-nzcomment.md) |
| 0.33 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.33 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.33 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.33 | 1 | [Card](../leboncoin-spark-web/spark-ui-components-card.md) |
| 0.33 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.33 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.34 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.34 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.34 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.34 | 1 | [Toast](../leboncoin-spark-web/spark-ui-components-toast.md) |
| 0.34 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.34 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-generic-avatargroup-avatargroup.md) |
| 0.35 | 1 | [Menu · @radix-ui/react-menu](../radix-ui-primitives/radix-ui-react-menu-menu.md) |
| 0.35 | 1 | [MenuSub](../radix-ui-primitives/radix-ui-react-menu-menusub.md) |
| 0.35 | 1 | [Callout](../leboncoin-spark-web/spark-callout.md) |
| 0.35 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.35 | 3 | [ContextMenu](../radix-ui-primitives/radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](../radix-ui-primitives/radix-ui-react-hover-card-hovercard.md) |
| 0.35 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.35 | 1 | [FloatingProvider](../tailwindlabs-headlessui/headlessui-react-floatingprovider.md) |
| 0.35 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.35 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.36 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.36 | 1 | [ToastProvider](../leboncoin-spark-web/spark-ui-components-toastprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/result/result.component.ts`
- Read on 2026-12-02
- Fingerprint `251f9cc774e2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
