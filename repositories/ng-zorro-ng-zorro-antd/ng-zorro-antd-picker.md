---
component: NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/picker.component.ts:Picker
name: Picker
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 67.95
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8333
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - ssr-compatibility
  - state-coverage
  - test-existence
  - tree-shakability
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-block.component.ts:NzColorBlock
  - ant-design/ant-design#components/modal/useModal/HookModal.tsx:HookModal
  - NG-ZORRO/ng-zorro-antd#components/statistic/countdown.component.ts:NzCountdown
  - ant-design/ant-design#components/statistic/Timer.tsx:StatisticTimer
  - ant-design/ant-design#components/typography/Link.tsx:Typography.Link
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 36cdb99dbc63
---

# Picker

[← all components](../../README.md) · 68.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Picker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Picker"]{1.000, 1.000, 0.000, 0.000, 0.833, 1.000, 1.000, 1.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 83% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: color, onNzOnChange, onNzOnChangeComplete, disabled. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
color-picker
└─ div
   ├─ div
   │  └─ color-handler
   └─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **color-picker** — Rhodist could not tell what kind of element \<color-picker> is.
- (~) **color-handler** — Rhodist could not tell what kind of element \<color-handler> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Picker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Picker: [0.93, 0.50] radius: 8, color: #1a7f37
    NzColorBlock: [0.82, 0.66]
    HookModal: [0.79, 0.35]
    NzCountdown: [0.56, 0.65]
    StatisticTimer: [0.26, 0.86]
    Typography.Link: [0.21, 0.69]
    Typography.Paragraph: [0.13, 0.90]
    Slider: [0.13, 0.31]
    NzTextareaCount: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.28 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.29 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.30 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.30 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.31 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.31 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.31 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.31 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.31 | 1 | [ColorPickerPanel](../ant-design-ant-design/antd-colorpickerpanel.md) |
| 0.31 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.31 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.31 | 1 | [ResizableTableContainer](../leboncoin-spark-web/spark-ui-components-resizabletablecontainer.md) |
| 0.31 | 1 | [NzEmptyDefault](ng-zorro-antd-nzemptydefault.md) |
| 0.31 | 1 | [NzGraphMinimap](ng-zorro-antd-nzgraphminimap.md) |
| 0.31 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.31 | 1 | [FocusSentinel](../tailwindlabs-headlessui/headlessui-vue-focussentinel.md) |
| 0.31 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.31 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.32 | 4 | [Menu.Group](../leboncoin-spark-web/spark-ui-components-menu-group.md), [Menu.Portal](../leboncoin-spark-web/spark-ui-components-menu-portal.md), [Menu.Positioner](../leboncoin-spark-web/spark-ui-components-menu-positioner.md), [Menu.RadioGroup](../leboncoin-spark-web/spark-ui-components-menu-radiogroup.md) |
| 0.32 | 1 | [NzTreeVirtualScrollView](ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.32 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.32 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.32 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.32 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.32 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.32 | 1 | [BaseAnchor](../tusen-ai-naive-ui/naive-ui-baseanchor.md) |
| 0.32 | 1 | [ResponseGrid](../react-component-table/rc-component-table-responsegrid.md) |
| 0.32 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.32 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.32 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.32 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/color-picker/src/components/picker.component.ts`
- Read on 2026-12-02
- Fingerprint `36cdb99dbc63`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
