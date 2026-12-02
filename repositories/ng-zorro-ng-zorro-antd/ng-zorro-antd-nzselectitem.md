---
component: NG-ZORRO/ng-zorro-antd#components/select/select-item.component.ts:NzSelectItem
name: NzSelectItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 69.02
dimensions:
  accessibility: 0.3333
  api-design: 0.875
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0.0357
  i18n: 1
  performance: 0.846
  resilience: 1
  security: 1
  testing: 0.3692
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - interaction-tests
  - keyboard-operability
  - semantic-elements
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic-content-value.component.ts:NzStatisticContentValue
  - NG-ZORRO/ng-zorro-antd#components/card/card-meta.component.ts:NzCardMeta
  - ant-design/ant-design#components/menu/menu.tsx:InternalMenu
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor-link.component.ts:NzAnchorLink
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 33b533e91834
---

# NzSelectItem

[← all components](../../README.md) · 69.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSelectItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSelectItem"]{0.333, 1.000, 0.875, 0.036, 0.369, 0.846, 0.938, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 88% |
| Documentation | 0.10 | 70% | 0 of 6 | 4%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 37%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 13% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, label, deletable, removeIcon, contentTemplateOutletContext, contentTemplateOutlet, onDelete. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 63% | Every input declares its type. | Add types to every public input. Untyped: disabled, displayLabelInHtml, deletable. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 1 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-select-item
├─ span         when displayLabelInHtml is true
├─ span         text from prop  ·  when displayLabelInHtml is false
└─ span         when deletable is true and disabled is false
   └─ nz-icon   when removeIcon is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-select-item** — Rhodist could not tell what kind of element \<nz-select-item> is.
- (!) **span** — Interactive, with no accessible name.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSelectItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSelectItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCascaderOption: [0.82, 0.73]
    NzStatisticContentValue: [0.38, 0.58]
    NzCardMeta: [0.33, 0.90]
    InternalMenu: [0.20, 0.55]
    NzAnchorLink: [0.20, 0.85]
    NzFloatButtonContent: [0.14, 0.78]
    NzBadgeSup: [0.08, 0.67]
    NzTableTitleFooter: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.26 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.27 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.28 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.28 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.28 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.28 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.28 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.28 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.29 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.29 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.29 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.30 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.30 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.30 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.30 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.30 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.30 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.30 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.30 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.30 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.30 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.30 | 1 | [MenuItemIndicator](../radix-ui-primitives/radix-ui-react-menu-menuitemindicator.md) |
| 0.30 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.30 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.30 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.31 | 1 | [Skeleton.Circle](../leboncoin-spark-web/spark-ui-components-skeleton-circle.md) |
| 0.31 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.31 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.31 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.31 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |
| 0.31 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.31 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.31 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/select/select-item.component.ts`
- Read on 2026-12-02
- Fingerprint `33b533e91834`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
