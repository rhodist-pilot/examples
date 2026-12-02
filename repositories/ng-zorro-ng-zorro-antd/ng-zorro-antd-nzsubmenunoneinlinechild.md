---
component: NG-ZORRO/ng-zorro-antd#components/menu/submenu-non-inline-child.component.ts:NzSubmenuNoneInlineChild
name: NzSubmenuNoneInlineChild
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 78.3
dimensions:
  accessibility: null
  api-design: 0.875
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8683
  resilience: 1
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu-inline-child.component.ts:NzSubmenuInlineChild
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-panel/tab-panel.ts:WaTabPanel
  - NG-ZORRO/ng-zorro-antd#components/space/space-compact.component.ts:NzSpaceCompact
  - NG-ZORRO/ng-zorro-antd#components/collapse/collapse.component.ts:NzCollapse
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-group.component.ts:NzFloatButtonGroup
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 42b8c8ef706e
---

# NzSubmenuNoneInlineChild

[← all components](../../README.md) · 78.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSubmenuNoneInlineChild
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzSubmenuNoneInlineChild"]{1.000, 0.875, 0.000, 0.569, 0.868, 0.938, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 88% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 87% |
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
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: menuClass, theme, mode, position, open, nzDisabled, nzTriggerSubMenuAction, onSubMenuMouseState. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
[nz-submenu-none-inline-child]
└─ div
   └─ ng-content                slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **\[nz-submenu-none-inline-child]** — Rhodist could not tell what kind of element <\[nz-submenu-none-inline-child]> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSubmenuNoneInlineChild
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSubmenuNoneInlineChild: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSubmenuInlineChild: [0.82, 0.15]
    WaTabPanel: [0.43, 0.85]
    NzSpaceCompact: [0.37, 0.37]
    NzCollapse: [0.28, 0.49]
    NzFloatButtonGroup: [0.25, 0.10]
    NzRibbon: [0.21, 0.42]
    WaRelativeTime: [0.20, 0.60]
    Layout.Content +2 tied: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [NzSubmenuInlineChild](ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.32 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.32 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.33 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.33 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.33 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.33 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.34 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.34 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.34 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.34 | 1 | [WaTag](../shoelace-style-webawesome/awesome-me-webawesome-watag.md) |
| 0.34 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.34 | 1 | [TransferFilter](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferfilter-transferfilter.md) |
| 0.34 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.34 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.34 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.34 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.35 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.35 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.35 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.35 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.35 | 1 | [ColorInputUnit](../tusen-ai-naive-ui/naive-ui-colorinputunit.md) |
| 0.35 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.35 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.35 | 1 | [WaDivider](../shoelace-style-webawesome/awesome-me-webawesome-wadivider.md) |
| 0.35 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.35 | 2 | [ComboboxItemProvider](../leboncoin-spark-web/spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](../leboncoin-spark-web/spark-ui-components-dropdownitemprovider.md) |
| 0.35 | 1 | [NzTabBody](ng-zorro-antd-nztabbody.md) |
| 0.35 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.35 | 1 | [RatingSimpleLarge](../leboncoin-spark-android/spark-ratingsimplelarge.md) |
| 0.35 | 1 | [Drawer](../ant-design-ant-design/antd-drawer.md) |
| 0.35 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.35 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.35 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.36 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.36 | 2 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/menu/submenu-non-inline-child.component.ts`
- Read on 2026-12-02
- Fingerprint `42b8c8ef706e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
