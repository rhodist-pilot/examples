---
component: NG-ZORRO/ng-zorro-antd#components/avatar/avatar.component.ts:NzAvatar
name: NzAvatar
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 73.87
dimensions:
  accessibility: 1
  api-design: 0.8197
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.7902
  resilience: 0.1364
  security: 0.8696
  testing: 0.3385
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - interaction-tests
  - loading-state-handling
  - null-tolerance
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/form/form-label.component.ts:NzFormLabel
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
  - NG-ZORRO/ng-zorro-antd#components/badge/badge.component.ts:NzBadge
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a59fc7fa12dd
---

# NzAvatar

[← all components](../../README.md) · 73.9 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzAvatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzAvatar"]{1.000, 1.000, 0.820, 0.000, 0.339, 0.790, 0.938, 1.000, 1.000, 0.136, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 82% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 34%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 79% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 14%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzShape, nzSize, nzGap, nzText, nzSrc, nzSrcSet, nzAlt, nzIcon, nzLoading, nzFetchPriority, onNzError. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 27% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 0 interactive, 3 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-avatar
├─ nz-icon     when nzIcon is true and hasIcon is true
├─ img         when nzIcon is false or hasIcon is false and nzSrc is true and hasSrc is true
├─ span        text from prop  ·  when nzIcon is false or hasIcon is false and nzSrc is false or hasSrc is false and nzText is true and hasText is true
└─ ng-content  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-avatar** — Rhodist could not tell what kind of element \<nz-avatar> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzAvatar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSpin: [0.82, 0.48]
    NzFormLabel: [0.41, 0.12]
    NzResizeHandle: [0.41, 0.48]
    NzBadge: [0.33, 0.40]
    NzSpace: [0.29, 0.32]
    NzEmpty: [0.09, 0.39]
    ConfigProvider: [0.08, 0.45]
    ScrollingList: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.31 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.31 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.32 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.32 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.34 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.35 | 1 | [ConfigProvider](../ant-design-ant-design/antd-configprovider.md) |
| 0.35 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.35 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.35 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.35 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.35 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.35 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.35 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.35 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.35 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.35 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.35 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.35 | 1 | [Avatar](../radix-ui-primitives/radix-ui-react-avatar-avatar.md) |
| 0.36 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.36 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.36 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.36 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.36 | 1 | [NzTreeNode](ng-zorro-antd-nztreenode.md) |
| 0.36 | 1 | [FormItemLabel](../ant-design-ant-design/antd-formitemlabel.md) |
| 0.36 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.36 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.36 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.37 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.37 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.37 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.37 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.37 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.37 | 1 | [NzRadio](ng-zorro-antd-nzradio.md) |
| 0.37 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.37 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.37 | 1 | [NzFilterTrigger](ng-zorro-antd-nzfiltertrigger.md) |
| 0.37 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.37 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/avatar/avatar.component.ts`
- Read on 2026-12-02
- Fingerprint `a59fc7fa12dd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
