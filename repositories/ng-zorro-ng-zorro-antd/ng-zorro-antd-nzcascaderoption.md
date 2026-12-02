---
component: NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
name: NzCascaderOption
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@laffery"
ownerSource: codeowners
version: 22.2.1
score: 73.67
dimensions:
  accessibility: 0.3333
  api-design: 0.9333
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8341
  resilience: 1
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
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
  - NG-ZORRO/ng-zorro-antd#components/card/card-meta.component.ts:NzCardMeta
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-content.component.ts:NzFloatButtonContent
  - NG-ZORRO/ng-zorro-antd#components/layout/sider-trigger.component.ts:NzSiderTrigger
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-node-title.component.ts:NzTreeNodeTitle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f2432743e48e
---

# NzCascaderOption

[← all components](../../README.md) · 73.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@laffery](https://github.com/laffery) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCascaderOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCascaderOption"]{0.333, 1.000, 0.933, 0.000, 0.831, 0.834, 0.938, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 93% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 4 of 5 | 83% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: optionTemplate, node, activated, highlightText, nzLabelProperty, columnIndex, expandIcon, dir, checkable, onCheck. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 1 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
[nz-cascader-option]
├─ span               when checkable is true
│  └─ span
├─ div                when optionTemplate is false
└─ div                when node.isLeaf is false or node.children.length is true or node.isLoading is true
   ├─ nz-icon         when node.isLoading is true
   └─ nz-icon         when node.isLoading is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **\[nz-cascader-option]** — Rhodist could not tell what kind of element <\[nz-cascader-option]> is.
- (!) **span** — Interactive, with no accessible name.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCascaderOption
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCascaderOption: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelectItem: [0.82, 0.30]
    NzCardMeta: [0.32, 0.64]
    NzFloatButtonContent: [0.25, 0.54]
    NzSiderTrigger: [0.22, 0.52]
    NzTreeNodeTitle: [0.21, 0.54]
    NzBadgeSup: [0.10, 0.44]
    NzFormLabel: [0.09, 0.10]
    Row: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.28 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.29 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.29 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.29 | 1 | [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) |
| 0.30 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.30 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.31 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.31 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.31 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.31 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.31 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.31 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.31 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.31 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.32 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.32 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.33 | 1 | [Cell](../tusen-ai-naive-ui/naive-ui-cell.md) |
| 0.33 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.33 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.33 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.33 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.33 | 1 | [TreeNodeCheckbox](../tusen-ai-naive-ui/naive-ui-treenodecheckbox.md) |
| 0.33 | 1 | [NzCronExpressionLabel](ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.33 | 1 | [Statistic](../tusen-ai-naive-ui/naive-ui-statistic.md) |
| 0.33 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.33 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.33 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.34 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.34 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.34 | 1 | [NzTreeDropIndicator](ng-zorro-antd-nztreedropindicator.md) |
| 0.34 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.34 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.34 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.34 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.34 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.34 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.34 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.34 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/cascader/cascader-option.component.ts`
- Read on 2026-12-02
- Fingerprint `f2432743e48e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
