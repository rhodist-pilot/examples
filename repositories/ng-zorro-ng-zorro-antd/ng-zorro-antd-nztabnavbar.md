---
component: NG-ZORRO/ng-zorro-antd#components/tabs/tab-nav-bar.component.ts:NzTabNavBar
name: NzTabNavBar
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 73.14
dimensions:
  accessibility: 0.9
  api-design: 0.8596
  code-quality: 0.8556
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.314
  resilience: 0.3
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 20
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - light-dependencies
  - loading-state-handling
  - required-input-defaults
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - small-files
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/layout/sider.component.ts:NzSider
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-format.component.ts:NzColorFormat
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/form/form-control.component.ts:NzFormControl
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-group.component.ts:NzFloatButtonGroup
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 59ed9761d3ef
---

# NzTabNavBar

[← all components](../../README.md) · 73.1 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTabNavBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTabNavBar"]{0.900, 1.000, 0.860, 0.000, 0.600, 0.314, 0.856, 1.000, 0.300, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 90% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 1 of 5 | 31%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 86% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onIndexFocused, onSelectFocusedIndex, onAddClicked, onTabScroll, position, addable, hideBar, addIcon, inkBarAnimated, extraTemplate, extraContents, indicator, selectedIndex. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'extraContents', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 168639 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Dependency weight | Performance | 27% | The component delivers little code from outside its own repository. | The component delivers 265.4 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Compressed bundle size | Performance | 29% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 24810 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 10 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Input defaults | API Design | 63% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| File size | Code Quality | 65% | The component is small enough to read in one sitting. | The component is 513 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 4 deep: 1 interactive, 4 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-tabs-nav              onKeydown
├─ div                   when startExtraContent is true
├─ div
│  └─ div                role="tablist"
│     ├─ ng-content      slot: default
│     ├─ button          when showAddButton is true  ·  role="tab"
│     └─ div
├─ nz-tab-nav-operation
├─ div                   when endExtraContent is true
└─ div                   when endExtraContent is false and extraTemplate is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-tabs-nav** — Rhodist could not tell what kind of element \<nz-tabs-nav> is.
- (!) **button** — Interactive, with no accessible name.
- (~) **nz-tab-nav-operation** — Rhodist could not tell what kind of element \<nz-tab-nav-operation> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTabNavBar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTabNavBar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSider: [0.82, 0.27]
    NzColorFormat: [0.37, 0.36]
    NzCascaderOption: [0.36, 0.52]
    NzFormControl: [0.36, 0.31]
    NzFloatButtonGroup: [0.32, 0.51]
    NzSelectItem: [0.16, 0.36]
    Picker: [0.14, 0.33]
    TabNavList: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.46 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.46 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.46 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.46 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.47 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.47 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.48 | 1 | [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) |
| 0.48 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.48 | 1 | [Layout.Sider](../ant-design-ant-design/antd-layout-sider.md) |
| 0.48 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.48 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.48 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.49 | 1 | [Popover](../ant-design-ant-design/antd-popover.md) |
| 0.49 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.49 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.49 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.49 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.49 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.49 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.49 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.50 | 1 | [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) |
| 0.50 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.50 | 1 | [CdkTable](../angular-components/angular-cdk-cdktable.md) |
| 0.50 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.50 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.50 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.50 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.50 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.50 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.50 | 1 | [ColorPickerPanel](../ant-design-ant-design/antd-colorpickerpanel.md) |
| 0.50 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.50 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.50 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.50 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.51 | 1 | [NzSplitterBar](ng-zorro-antd-nzsplitterbar.md) |
| 0.51 | 1 | [WaTabGroup](../shoelace-style-webawesome/awesome-me-webawesome-watabgroup.md) |
| 0.51 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.51 | 1 | [Searchbar](ng-zorro-antd-searchbar.md) |
| 0.51 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |

## Where these numbers came from

- Source: `components/tabs/tab-nav-bar.component.ts`
- Read on 2026-12-02
- Fingerprint `59ed9761d3ef`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
