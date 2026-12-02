---
component: NG-ZORRO/ng-zorro-antd#components/float-button/float-button-group.component.ts:NzFloatButtonGroup
name: NzFloatButtonGroup
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 73.4
dimensions:
  accessibility: null
  api-design: 0.9833
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.4863
  resilience: 1
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - interaction-tests
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/layout/sider.component.ts:NzSider
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu-non-inline-child.component.ts:NzSubmenuNoneInlineChild
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu.component.ts:NzSubMenu
  - NG-ZORRO/ng-zorro-antd#components/steps/steps.component.ts:NzSteps
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 625c4c252ae0
---

# NzFloatButtonGroup

[← all components](../../README.md) · 73.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzFloatButtonGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzFloatButtonGroup"]{1.000, 0.983, 0.000, 0.308, 0.486, 0.938, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 98% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 49%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzHref, nzTarget, nzType, nzIcon, nzDescription, nzShape, nzTrigger, nzOpen, nzPlacement, onNzOnOpenChange, onNzOpenChange. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 124749 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Compressed bundle size | Performance | 53% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 19896 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 0 interactive, 4 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-float-button-group
├─ div                 when open is true
├─ nz-float-button     when isMenuMode is true
├─ ng-content          slot: default  ·  conditionally
└─ nz-icon             conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-float-button-group** — Rhodist could not tell what kind of element \<nz-float-button-group> is.
- (~) **nz-float-button** — Rhodist could not tell what kind of element \<nz-float-button> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzFloatButtonGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzFloatButtonGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSider: [0.82, 0.11]
    NzSubmenuNoneInlineChild: [0.63, 0.77]
    NzCascaderOption: [0.46, 0.51]
    NzSubMenu: [0.38, 0.51]
    NzSteps: [0.24, 0.70]
    NzSelectItem: [0.12, 0.26]
    NzFloatButtonTop: [0.10, 0.10]
    NzSubMenuTitle: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.33 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.34 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.34 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.35 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.36 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.36 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.36 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.36 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.37 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.37 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.37 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.37 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.37 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.38 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.38 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.39 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.39 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.39 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.39 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.39 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.39 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.39 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.39 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.39 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.39 | 1 | [WaFormatDate](../shoelace-style-webawesome/awesome-me-webawesome-waformatdate.md) |
| 0.39 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.40 | 1 | [OverrideProvider](../ant-design-ant-design/antd-overrideprovider.md) |
| 0.40 | 1 | [NzSplitterPanel](ng-zorro-antd-nzsplitterpanel.md) |
| 0.40 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.40 | 1 | [NoCompactStyle](../ant-design-ant-design/antd-nocompactstyle.md) |
| 0.40 | 1 | [BackTop](../ant-design-ant-design/antd-components-float-button-backtop-backtop.md) |
| 0.40 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.40 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.40 | 1 | [NzImageView](ng-zorro-antd-nzimageview.md) |
| 0.40 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.40 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.40 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/float-button/float-button-group.component.ts`
- Read on 2026-12-02
- Fingerprint `625c4c252ae0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
