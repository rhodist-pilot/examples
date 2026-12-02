---
component: NG-ZORRO/ng-zorro-antd#components/alert/alert.component.ts:NzAlert
name: NzAlert
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 83.49
dimensions:
  accessibility: 1
  api-design: 0.9238
  code-quality: 0.9188
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.7844
  resilience: 1
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/qr-code/qrcode.component.ts:NzQRCode
  - NG-ZORRO/ng-zorro-antd#components/divider/divider.component.ts:NzDivider
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic.component.ts:NzStatistic
  - NG-ZORRO/ng-zorro-antd#components/select/select-item.component.ts:NzSelectItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3a3e1b1150d8
---

# NzAlert

[← all components](../../README.md) · 83.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzAlert
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzAlert"]{1.000, 1.000, 0.924, 0.000, 0.769, 0.784, 0.919, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 92% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 4 of 5 | 78% |
| Code Quality | 0.08 | 70% | 6 of 7 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAction, nzCloseText, nzIconType, nzMessage, nzDescription, nzType, nzCloseable, nzShowIcon, nzBanner, nzNoAnimation, nzIcon, onNzOnClose. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 3 deep: 1 interactive, 10 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div            when closed is false
├─ div         when nzShowIcon is true
│  └─ nz-icon  when nzIcon is false
├─ div         when nzMessage is true or nzDescription is true
│  ├─ span     when nzMessage is true
│  └─ span     when nzDescription is true
├─ div         when nzAction is true
└─ button      when nzCloseable is true or nzCloseText is true
   ├─ span     text from prop  ·  when nzCloseText is true
   └─ nz-icon  when nzCloseText is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzAlert
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzAlert: [0.93, 0.50] radius: 8, color: #1a7f37
    NzQRCode: [0.82, 0.41]
    NzDivider: [0.56, 0.29]
    NzCascaderOption: [0.25, 0.30]
    NzStatistic: [0.25, 0.23]
    NzSelectItem: [0.15, 0.20]
    DropdownMenu: [0.15, 0.10]
    Statistic: [0.11, 0.17]
    NzRibbon: [0.08, 0.37]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.35 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.39 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.39 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.40 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.40 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.40 | 1 | [Statistic](../tusen-ai-naive-ui/naive-ui-statistic.md) |
| 0.41 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.41 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.41 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.41 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.41 | 1 | [WaTag](../shoelace-style-webawesome/awesome-me-webawesome-watag.md) |
| 0.41 | 1 | [NzProgress](ng-zorro-antd-nzprogress.md) |
| 0.41 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.41 | 1 | [NzHashCode](ng-zorro-antd-nzhashcode.md) |
| 0.41 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.42 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.42 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.42 | 1 | [NzMessage](ng-zorro-antd-nzmessage.md) |
| 0.42 | 1 | [NzNotification](ng-zorro-antd-nznotification.md) |
| 0.42 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.42 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.42 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.42 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.42 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.42 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.42 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.43 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.43 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.43 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.43 | 1 | [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) |
| 0.43 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.43 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.43 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.43 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.43 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.43 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.43 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.43 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/alert/alert.component.ts`
- Read on 2026-12-02
- Fingerprint `3a3e1b1150d8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
