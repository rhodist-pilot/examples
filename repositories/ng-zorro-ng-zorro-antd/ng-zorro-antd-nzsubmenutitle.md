---
component: NG-ZORRO/ng-zorro-antd#components/menu/submenu-title.component.ts:NzSubMenuTitle
name: NzSubMenuTitle
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 73.1
dimensions:
  accessibility: 0.3333
  api-design: 0.9583
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.8372
  resilience: 1
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/select/select-item.component.ts:NzSelectItem
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/select/select-clear.component.ts:NzSelectClear
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor-link.component.ts:NzAnchorLink
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-group.component.ts:NzFloatButtonGroup
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f176a268f202
---

# NzSubMenuTitle

[← all components](../../README.md) · 73.1 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSubMenuTitle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSubMenuTitle"]{0.333, 1.000, 0.958, 0.000, 0.569, 0.837, 0.938, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 96% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 84% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzIcon, nzTitle, nzDisabled, paddingLeft, mode, nzTriggerSubMenuAction, onToggleSubMenu, onSubMenuMouseState. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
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

7 elements, nested 3 deep: 1 interactive, 3 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
[nz-submenu-title]
├─ nz-icon          when nzIcon is true
├─ span             text from prop
├─ ng-content       slot: default
├─ span             when isMenuInsideDropdown is true
│  └─ nz-icon
└─ span             when isMenuInsideDropdown is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **\[nz-submenu-title]** — Responds to pointer input but not to the keyboard.
- (~) **\[nz-submenu-title]** — Rhodist could not tell what kind of element <\[nz-submenu-title]> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSubMenuTitle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSubMenuTitle: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelectItem: [0.82, 0.32]
    NzCascaderOption: [0.69, 0.53]
    NzSelectClear: [0.20, 0.31]
    NzAnchorLink: [0.19, 0.63]
    NzFloatButtonGroup: [0.12, 0.51]
    NzFormLabel: [0.12, 0.10]
    NzMenuItem: [0.10, 0.17]
    NzFloatButtonTop: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.31 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.35 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.36 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.36 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.36 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.36 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.37 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.37 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.37 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.37 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.37 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.38 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.38 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.38 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.38 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.38 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.38 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.38 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.38 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.38 | 1 | [NzTag](ng-zorro-antd-nztag.md) |
| 0.39 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.39 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.39 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.39 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.39 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.39 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.39 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.39 | 1 | [BackTop](../ant-design-ant-design/antd-components-float-button-backtop-backtop.md) |
| 0.39 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.39 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.39 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.40 | 1 | [NzTdAddOn](ng-zorro-antd-nztdaddon.md) |
| 0.40 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.40 | 1 | [NzFilterTrigger](ng-zorro-antd-nzfiltertrigger.md) |
| 0.40 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.40 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.40 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.40 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.40 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |

## Where these numbers came from

- Source: `components/menu/submenu-title.component.ts`
- Read on 2026-12-02
- Fingerprint `f176a268f202`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
