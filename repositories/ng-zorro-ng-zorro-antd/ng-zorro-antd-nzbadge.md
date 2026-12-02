---
component: NG-ZORRO/ng-zorro-antd#components/badge/badge.component.ts:NzBadge
name: NzBadge
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 71.5
dimensions:
  accessibility: null
  api-design: 0.74
  code-quality: 0.8917
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 0.6154
  security: 1
  testing: 0.48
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
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/badge/badge-sup.component.ts:NzBadgeSup
  - NG-ZORRO/ng-zorro-antd#components/watermark/watermark.component.ts:NzWatermark
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/layout/sider-trigger.component.ts:NzSiderTrigger
  - NG-ZORRO/ng-zorro-antd#components/form/form-label.component.ts:NzFormLabel
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: ad29c8fd0035
---

# NzBadge

[← all components](../../README.md) · 71.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzBadge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzBadge"]{1.000, 0.740, 0.000, 0.480, 0.595, 0.892, 1.000, 0.615, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 74% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 48%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 89% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 62% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzShowZero, nzShowDot, nzStandalone, nzDot, nzOverflowCount, nzColor, nzStyle, nzText, nzTitle, nzStatus, nzCount, nzOffset, nzSize. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 62% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Typed inputs | API Design | 69% | Every input declares its type. | Add types to every public input. Untyped: nzShowZero, nzShowDot, nzStandalone, nzDot. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 10% | Raw bundle is 43004 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/badge/badge.component.ts:96` | `unicorn/no-useless-fallback-in-spread` | error | Empty fallbacks in spreads are unnecessary |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 0 interactive, 3 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-badge
├─ span          when showSup is false and nzCount is false
├─ span          when showSup is false and nzCount is false
├─ ng-content    slot: default
└─ nz-badge-sup  when showSup is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-badge** — Rhodist could not tell what kind of element \<nz-badge> is.
- (~) **nz-badge-sup** — Rhodist could not tell what kind of element \<nz-badge-sup> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzBadge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    NzBadgeSup: [0.82, 0.46]
    NzWatermark: [0.50, 0.58]
    NzSpin: [0.21, 0.52]
    NzSiderTrigger: [0.18, 0.58]
    NzFormLabel: [0.13, 0.23]
    ScrollingList: [0.11, 0.90]
    NzStatistic: [0.10, 0.39]
    NzDivider: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.28 | 1 | [NzWatermark](ng-zorro-antd-nzwatermark.md) |
| 0.30 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.30 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.30 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.30 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.31 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.31 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.31 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.31 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.32 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.32 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.33 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.33 | 1 | [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) |
| 0.33 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.33 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.33 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.33 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.33 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.33 | 1 | [Badge](../ant-design-ant-design/antd-badge.md) |
| 0.33 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.33 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.33 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.33 | 1 | [Code](../tusen-ai-naive-ui/naive-ui-code.md) |
| 0.33 | 1 | [Form](../ant-design-ant-design/antd-form.md) |
| 0.33 | 1 | [Tooltip](../ant-design-ant-design/antd-tooltip.md) |
| 0.34 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.34 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.34 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.34 | 1 | [ConfigProvider](../ant-design-ant-design/antd-configprovider.md) |
| 0.34 | 1 | [Cell](../tusen-ai-naive-ui/naive-ui-cell.md) |
| 0.34 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.35 | 1 | [NzSplitterPanel](ng-zorro-antd-nzsplitterpanel.md) |
| 0.35 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.35 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.35 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.35 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.35 | 1 | [NzImageView](ng-zorro-antd-nzimageview.md) |
| 0.35 | 1 | [Image](../ant-design-ant-design/antd-image.md) |
| 0.35 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |

## Where these numbers came from

- Source: `components/badge/badge.component.ts`
- Read on 2026-12-02
- Fingerprint `ad29c8fd0035`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
