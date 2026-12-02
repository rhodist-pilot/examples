---
component: NG-ZORRO/ng-zorro-antd#components/qr-code/qrcode.component.ts:NzQRCode
name: NzQRCode
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 78.99
dimensions:
  accessibility: 1
  api-design: 0.9429
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.3689
  resilience: 1
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - import-hygiene
  - input-documentation
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/alert/alert.component.ts:NzAlert
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/hash-code/hash-code.component.ts:NzHashCode
  - NG-ZORRO/ng-zorro-antd#components/divider/divider.component.ts:NzDivider
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic.component.ts:NzStatistic
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ffb280ff341f
---

# NzQRCode

[← all components](../../README.md) · 79.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzQRCode
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzQRCode"]{1.000, 1.000, 0.943, 0.000, 0.538, 0.369, 0.938, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 94% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 37%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzValue, nzType, nzColor, nzBgColor, nzSize, nzIcon, nzIconSize, nzBordered, nzStatus, nzLevel, nzStatusRender, nzBoostLevel, nzPadding, onNzRefresh. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 185469 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Compressed bundle size | Performance | 10% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 28596 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

13 elements, nested 5 deep: 1 interactive, 7 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-qrcode
├─ div               when nzStatusRender is true
├─ div               when nzStatusRender is false and nzStatus is not 'active'
│  ├─ nz-spin        when nzStatus is 'loading'
│  ├─ div            when nzStatus is not 'loading' and nzStatus is 'expired'
│  │  ├─ p           text from prop
│  │  └─ button
│  │     ├─ nz-icon
│  │     └─ span     text from prop
│  └─ div            when nzStatus is not 'loading' and nzStatus is not 'expired' and nzStatus is 'scanned'
│     └─ p           text from prop
├─ nz-qrcode-canvas  when nzType is 'canvas'
└─ nz-qrcode-svg     when nzType is not 'canvas' and nzType is 'svg'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-qrcode** — Rhodist could not tell what kind of element \<nz-qrcode> is.
- (~) **nz-spin** — Rhodist could not tell what kind of element \<nz-spin> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-qrcode-canvas** — Rhodist could not tell what kind of element \<nz-qrcode-canvas> is.
- (~) **nz-qrcode-svg** — Rhodist could not tell what kind of element \<nz-qrcode-svg> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzQRCode
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzQRCode: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAlert: [0.82, 0.62]
    NzCascaderOption: [0.30, 0.36]
    NzHashCode: [0.28, 0.20]
    NzDivider: [0.26, 0.35]
    NzStatistic: [0.23, 0.27]
    NzProgress: [0.11, 0.10]
    WaStep: [0.10, 0.60]
    NzCheckList: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.39 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.40 | 1 | [NzHashCode](ng-zorro-antd-nzhashcode.md) |
| 0.40 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.40 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.42 | 1 | [NzProgress](ng-zorro-antd-nzprogress.md) |
| 0.42 | 1 | [WaStep](../shoelace-style-webawesome/awesome-me-webawesome-wastep.md) |
| 0.43 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.43 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.43 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.43 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.43 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.43 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.43 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.44 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.44 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.45 | 1 | [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) |
| 0.45 | 1 | [WaPopup](../shoelace-style-webawesome/awesome-me-webawesome-wapopup.md) |
| 0.45 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.45 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.45 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.45 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.46 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.46 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.46 | 1 | [WaZoomableFrame](../shoelace-style-webawesome/awesome-me-webawesome-wazoomableframe.md) |
| 0.46 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.46 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.46 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.46 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.46 | 1 | [WaFormatDate](../shoelace-style-webawesome/awesome-me-webawesome-waformatdate.md) |
| 0.47 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.47 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.47 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.47 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.47 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.47 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.47 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.47 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.47 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.47 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |

## Where these numbers came from

- Source: `components/qr-code/qrcode.component.ts`
- Read on 2026-12-02
- Fingerprint `ffb280ff341f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
