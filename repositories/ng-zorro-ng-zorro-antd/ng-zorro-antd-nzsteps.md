---
component: NG-ZORRO/ng-zorro-antd#components/steps/steps.component.ts:NzSteps
name: NzSteps
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 76.31
dimensions:
  accessibility: null
  api-design: 0.9051
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 0.4445
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/layout/sider.component.ts:NzSider
  - NG-ZORRO/ng-zorro-antd#components/select/option.component.ts:NzOption
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
  - NG-ZORRO/ng-zorro-antd#components/space/space-compact.component.ts:NzSpaceCompact
  - NG-ZORRO/ng-zorro-antd#components/collapse/collapse.component.ts:NzCollapse
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 8345225a9345
---

# NzSteps

[← all components](../../README.md) · 76.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSteps
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzSteps"]{1.000, 0.905, 0.000, 0.769, 0.595, 0.917, 1.000, 0.445, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 91% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 44%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzCurrent, nzDirection, nzLabelPlacement, nzType, nzSize, nzStartIndex, nzStatus, nzProgressDot, onNzIndexChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 39% | Raw bundle is 68166 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-steps
└─ ng-content  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-steps** — Rhodist could not tell what kind of element \<nz-steps> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSteps
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSteps: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSider: [0.82, 0.10]
    NzOption: [0.74, 0.26]
    NzResizeHandle: [0.74, 0.30]
    NzSpaceCompact: [0.74, 0.49]
    NzCollapse: [0.53, 0.51]
    NzDivider: [0.43, 0.30]
    NzGraphNode: [0.40, 0.17]
    NzGraphEdge: [0.08, 0.17]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.28 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.28 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.28 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.29 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.30 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.30 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.32 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.32 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.32 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.33 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.33 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.33 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.33 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.34 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.34 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.34 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.35 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.35 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.35 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.35 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.35 | 1 | [NzSplitterPanel](ng-zorro-antd-nzsplitterpanel.md) |
| 0.35 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.36 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.36 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.36 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.36 | 1 | [WaFormatDate](../shoelace-style-webawesome/awesome-me-webawesome-waformatdate.md) |
| 0.36 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.36 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.36 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.36 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.36 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.36 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.37 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.37 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.37 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.37 | 1 | [Tooltip](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.37 | 1 | [NzDescriptionsItem](ng-zorro-antd-nzdescriptionsitem.md) |
| 0.37 | 1 | [DialogPanel](../tailwindlabs-headlessui/headlessui-vue-dialogpanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/steps/steps.component.ts`
- Read on 2026-12-02
- Fingerprint `8345225a9345`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
