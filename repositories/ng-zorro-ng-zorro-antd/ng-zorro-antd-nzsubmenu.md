---
component: NG-ZORRO/ng-zorro-antd#components/menu/submenu.component.ts:NzSubMenu
name: NzSubMenu
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 73.57
dimensions:
  accessibility: null
  api-design: 0.9333
  code-quality: 0.925
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5057
  resilience: 0.5
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - light-dependencies
  - loading-state-handling
  - small-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/steps/steps.component.ts:NzSteps
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/layout/sider.component.ts:NzSider
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-top.component.ts:NzFloatButtonTop
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d852399e3343
---

# NzSubMenu

[← all components](../../README.md) · 73.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSubMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzSubMenu"]{1.000, 0.933, 0.000, 0.569, 0.506, 0.925, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 93% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 51%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 93% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzTheme, nzMenuClassName, nzPaddingLeft, nzTitle, nzIcon, nzTriggerSubMenuAction, nzOpen, nzDisabled, nzPlacement, onNzOpenChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Bundle size | Performance | 7% | The component's built code stays within the organization's budget for its category. | Raw bundle is 87995 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Dependency weight | Performance | 35% | The component delivers little code from outside its own repository. | The component delivers 184.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 0 interactive, 4 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
[nz-submenu]
├─ div
│  └─ ng-content  slot: title  ·  when nzTitle is false
├─ div            when mode is 'inline'
├─ div            conditionally
└─ ng-content     slot: default  ·  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **\[nz-submenu]** — Rhodist could not tell what kind of element <\[nz-submenu]> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSubMenu
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSubMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSpin: [0.82, 0.49]
    NzSteps: [0.51, 0.61]
    NzUpload: [0.24, 0.10]
    NzSider: [0.19, 0.29]
    NzFloatButtonTop: [0.19, 0.28]
    NzSpace: [0.17, 0.38]
    NzResizeHandle: [0.16, 0.49]
    NzFloatButtonGroup: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.33 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.34 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.34 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.34 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.34 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.34 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.34 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.34 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.35 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.35 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.36 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.37 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.37 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.37 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.37 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.37 | 1 | [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) |
| 0.37 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.37 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.38 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.38 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.38 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.38 | 1 | [NzWatermark](ng-zorro-antd-nzwatermark.md) |
| 0.39 | 1 | [NzAffix](ng-zorro-antd-nzaffix.md) |
| 0.39 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.39 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.39 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.39 | 1 | [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) |
| 0.39 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.39 | 1 | [NzResult](ng-zorro-antd-nzresult.md) |
| 0.39 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.39 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.39 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.39 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.39 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.40 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.40 | 1 | [Tooltip](../storybookjs-storybook/storybook-tooltip.md) |
| 0.40 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.40 | 1 | [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) |
| 0.40 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |

## Where these numbers came from

- Source: `components/menu/submenu.component.ts`
- Read on 2026-12-02
- Fingerprint `d852399e3343`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
