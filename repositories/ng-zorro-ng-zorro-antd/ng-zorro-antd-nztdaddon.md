---
component: NG-ZORRO/ng-zorro-antd#components/table/src/cell/td-addon.component.ts:NzTdAddOn
name: NzTdAddOn
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 67.99
dimensions:
  accessibility: 0.75
  api-design: 0.7712
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - button-name
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/select/select-item.component.ts:NzSelectItem
  - acme/design-system#feature-vue-indirection/src/Chip/Chip.ts:Chip
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu-title.component.ts:NzSubMenuTitle
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - acme/design-system#feature-rhodist-ignore/src/Banner/Banner.vue:Banner
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 54c1cbabf856
---

# NzTdAddOn

[← all components](../../README.md) · 68.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzTdAddOn
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTdAddOn"]{0.750, 1.000, 0.771, 0.000, 0.000, 0.595, 0.917, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 77% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzChecked, nzDisabled, nzIndeterminate, nzLabel, nzIndentSize, nzShowExpand, nzShowCheckbox, nzExpand, nzExpandIcon, onNzCheckedChange, onNzExpandChange. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Typed inputs | API Design | 36% | Every input declares its type. | Add types to every public input. Untyped: nzChecked, nzDisabled, nzIndeterminate, nzIndentSize, nzShowExpand, nzShowCheckbox, nzExpand. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 54% | Raw bundle is 59250 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 2 deep: 1 interactive, 5 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
td
├─ nz-row-indent  when nzShowExpand is true or nzIndentSize is greater than 0
├─ button         when nzExpandIcon is false
├─ label          when nzShowCheckbox is true  ·  aria-label="(dynamic)"
├─ span           when ellipsisDir.nzEllipsis is true and fixedDir is true
└─ ng-content     slot: default  ·  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-row-indent** — Rhodist could not tell what kind of element \<nz-row-indent> is.
- (!) **button** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTdAddOn
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTdAddOn: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelectItem: [0.82, 0.49]
    Chip · fixture/feature-vue-indirection: [0.77, 0.90]
    NzSubMenuTitle: [0.54, 0.57]
    NzCascaderOption: [0.48, 0.58]
    Banner: [0.31, 0.81]
    NzThSelection: [0.28, 0.36]
    Alert: [0.22, 0.88]
    NavigationMenuTrigger: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.38 | 1 | [Chip · @fixture/feature-vue-indirection](../acme-design-system/fixture-feature-vue-indirection-chip.md) |
| 0.40 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.40 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.41 | 1 | [Banner](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.41 | 1 | [NzThSelection](ng-zorro-antd-nzthselection.md) |
| 0.41 | 1 | [Alert](../acme-design-system/fixture-feature-vue-jsx-alert.md) |
| 0.42 | 1 | [NavigationMenuTrigger](../huntabyte-bits-ui/bits-ui-navigationmenutrigger.md) |
| 0.43 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.43 | 1 | [PopoverTrigger](../huntabyte-bits-ui/bits-ui-popovertrigger.md) |
| 0.43 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.43 | 1 | [NzFilterTrigger](ng-zorro-antd-nzfiltertrigger.md) |
| 0.43 | 1 | [Arrow](../huntabyte-bits-ui/bits-ui-arrow.md) |
| 0.43 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.44 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.44 | 1 | [MenuTrigger](../huntabyte-bits-ui/bits-ui-menutrigger.md) |
| 0.44 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.44 | 1 | [NzTag](ng-zorro-antd-nztag.md) |
| 0.44 | 2 | [TableCell](../huntabyte-bits-ui/docs-tablecell.md), [Td · docs](../huntabyte-bits-ui/docs-td.md) |
| 0.44 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.44 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.44 | 1 | [CollapsibleForceMountTest](../sveltejs-kit/tests-collapsibleforcemounttest.md) |
| 0.44 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.44 | 1 | [Tag](../acme-design-system/fixture-feature-unshipped-demo-tag.md) |
| 0.44 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.44 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.44 | 1 | [Chip · @fixture/feature-npm-peers](../acme-design-system/fixture-feature-npm-peers-chip.md) |
| 0.44 | 2 | [MenubarTrigger](../huntabyte-bits-ui/bits-ui-menubartrigger.md), [SelectTrigger](../huntabyte-bits-ui/bits-ui-selecttrigger.md) |
| 0.44 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.44 | 1 | [Td · naive-ui](../tusen-ai-naive-ui/naive-ui-td.md) |
| 0.44 | 2 | [AlertDialogForceMountTest](../sveltejs-kit/tests-alertdialogforcemounttest.md), [DialogForceMountTest](../sveltejs-kit/tests-dialogforcemounttest.md) |
| 0.44 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.44 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.44 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.44 | 1 | [NzModalClose](ng-zorro-antd-nzmodalclose.md) |
| 0.44 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.45 | 1 | [PaginationPage](../huntabyte-bits-ui/bits-ui-paginationpage.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/table/src/cell/td-addon.component.ts`
- Read on 2026-12-02
- Fingerprint `54c1cbabf856`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
