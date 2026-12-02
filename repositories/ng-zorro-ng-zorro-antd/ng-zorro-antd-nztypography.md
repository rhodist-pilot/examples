---
component: NG-ZORRO/ng-zorro-antd#components/typography/typography.component.ts:NzTypography
name: NzTypography
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 71.26
dimensions:
  accessibility: 1
  api-design: 0.7146
  code-quality: 0.934
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.2964
  resilience: 0.3611
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - small-bundle
  - small-compressed-bundle
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/avatar/avatar.component.ts:NzAvatar
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/layout/sider.component.ts:NzSider
  - NG-ZORRO/ng-zorro-antd#components/steps/steps.component.ts:NzSteps
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu.component.ts:NzSubMenu
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3d896926a204
---

# NzTypography

[← all components](../../README.md) · 71.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTypography
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTypography"]{1.000, 1.000, 0.715, 0.000, 0.769, 0.296, 0.934, 1.000, 0.000, 0.361, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 71% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 2 of 5 | 30%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 93% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 36%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzCopyable, nzEditable, nzDisabled, nzExpandable, nzEllipsis, nzCopyTooltips, nzCopyIcons, nzEditTooltip, nzEditIcon, nzContent, nzEllipsisRows, nzType, nzCopyText, nzSuffix, onNzContentChange, onNzCopy, onNzExpandChange, onNzOnEllipsis. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 260020 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 39562 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 9 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 64% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 2 deep: 1 interactive, 5 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-typography
├─ ng-content    slot: default  ·  when content is false
├─ span          when expanded is false and canCssEllipsis is false
├─ a             text from computed  ·  when nzExpandable is true and isEllipsis is true
├─ nz-text-edit  when nzEditable is true
└─ nz-text-copy  when nzCopyable is true and editing is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-typography** — Rhodist could not tell what kind of element \<nz-typography> is.
- (~) **nz-text-edit** — Rhodist could not tell what kind of element \<nz-text-edit> is.
- (~) **nz-text-copy** — Rhodist could not tell what kind of element \<nz-text-copy> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTypography
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTypography: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAvatar: [0.82, 0.59]
    NzSpin: [0.35, 0.57]
    NzSider: [0.33, 0.33]
    NzSteps: [0.30, 0.71]
    NzSubMenu: [0.27, 0.58]
    NzBadge: [0.16, 0.50]
    NzFloatButtonGroup: [0.09, 0.58]
    NzUpload: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.44 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.44 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.44 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.44 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.44 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.45 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.45 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.45 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.46 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.46 | 1 | [NzTdAddOn](ng-zorro-antd-nztdaddon.md) |
| 0.46 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.46 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.47 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.47 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.47 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.48 | 1 | [NzTag](ng-zorro-antd-nztag.md) |
| 0.48 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.48 | 1 | [NzSegmented](ng-zorro-antd-nzsegmented.md) |
| 0.48 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.48 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.48 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.49 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.49 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.49 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.49 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.49 | 1 | [WaPopup](../shoelace-style-webawesome/awesome-me-webawesome-wapopup.md) |
| 0.49 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.49 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.50 | 1 | [WaNumberTicker](../shoelace-style-webawesome/awesome-me-webawesome-wanumberticker.md) |
| 0.50 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.50 | 1 | [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) |
| 0.50 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.50 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.50 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.50 | 1 | [Select](../ant-design-ant-design/antd-select.md) |
| 0.50 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.50 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.51 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.51 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |

## Where these numbers came from

- Source: `components/typography/typography.component.ts`
- Read on 2026-12-02
- Fingerprint `3d896926a204`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
