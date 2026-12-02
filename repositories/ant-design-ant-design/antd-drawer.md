---
component: ant-design/ant-design#components/drawer/Drawer.tsx:Drawer
name: Drawer
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 76.07
dimensions:
  accessibility: 1
  api-design: 0.6667
  code-quality: 0.9195
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.2222
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - simple-functions
  - ssr-compatibility
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-node-switcher.component.ts:NzTreeNodeSwitcher
  - leboncoin/spark-web#packages/components/src/skeleton/SkeletonItem.tsx:Skeleton.Rectangle
  - NG-ZORRO/ng-zorro-antd#components/tabs/tab-add-button.component.ts:NzTabAddButton
  - NG-ZORRO/ng-zorro-antd#components/tabs/tab-close-button.component.ts:NzTabCloseButton
  - leboncoin/spark-web#packages/components/src/skeleton/SkeletonItem.tsx:Skeleton.Circle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: da8a76f4f121
---

# Drawer

[← all components](../../README.md) · 76.1 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Drawer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Drawer"]{1.000, 1.000, 0.667, 0.143, 0.880, 0.500, 0.919, 1.000, 0.222, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 22%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, resizable, open, afterOpenChange, destroyOnClose, destroyOnHidden, maskClosable, mask, focusable. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 22% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Complexity | Code Quality | 50% | No function in the component is too complex to follow. | The most complex function scores 20 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ContextIsolator
└─ zIndexContext.Provider
   └─ RcDrawer             aria-labelledby="(dynamic)"
      └─ DrawerPanel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **zIndexContext.Provider** — Rhodist could not tell what kind of element \<zIndexContext.Provider> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ContextIsolator](antd-contextisolator.md) | `../_util/ContextIsolator` | 73.5 |
| [DrawerPanel](antd-drawerpanel.md) | `./DrawerPanel` | 67.6 |
| RcDrawer | `@rc-component/drawer` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Drawer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Drawer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeNodeSwitcher: [0.82, 0.10]
    Skeleton.Rectangle: [0.65, 0.61]
    NzTabAddButton +1 tied: [0.50, 0.67]
    Skeleton.Circle: [0.48, 0.73]
    Row: [0.24, 0.61]
    NzTabBody: [0.15, 0.72]
    NzTableTitleFooter: [0.10, 0.55]
    Carousel.NextButton +1 tied: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [NzTreeNodeSwitcher](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeswitcher.md) |
| 0.24 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.24 | 2 | [NzTabAddButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabclosebutton.md) |
| 0.24 | 1 | [Skeleton.Circle](../leboncoin-spark-web/spark-ui-components-skeleton-circle.md) |
| 0.25 | 1 | [Row](antd-components-grid-row-row.md) |
| 0.25 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.25 | 1 | [NzTableTitleFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabletitlefooter.md) |
| 0.26 | 2 | [Carousel.NextButton](../leboncoin-spark-web/spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](../leboncoin-spark-web/spark-ui-components-carousel-prevbutton.md) |
| 0.26 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.26 | 1 | [CheckboxLabel](../leboncoin-spark-web/spark-ui-components-checkboxlabel.md) |
| 0.26 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.26 | 1 | [NzOptionItemGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptionitemgroup.md) |
| 0.26 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.26 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.26 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |
| 0.26 | 1 | [NzCardMeta](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardmeta.md) |
| 0.27 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.27 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.27 | 1 | [InternalMenu](antd-internalmenu.md) |
| 0.27 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.27 | 1 | [NzFormItemFeedbackIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.27 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlist-transferlist.md) |
| 0.27 | 1 | [PurePanel](antd-components-tour-purepanel-purepanel.md) |
| 0.27 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.27 | 1 | [NzGraphEdge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphedge.md) |
| 0.27 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.27 | 1 | [CollapseTransition](../tusen-ai-naive-ui/naive-ui-collapsetransition.md) |
| 0.27 | 2 | [RadioLabel](../leboncoin-spark-web/spark-ui-components-radiolabel.md), [SwitchLabel](../leboncoin-spark-web/spark-ui-components-switchlabel.md) |
| 0.27 | 1 | [Base](antd-base.md) |
| 0.27 | 1 | [RadioGroupOption](../tailwindlabs-headlessui/headlessui-react-radiogroupoption.md) |
| 0.27 | 1 | [Progress.Track](../leboncoin-spark-web/spark-ui-components-progress-track.md) |
| 0.27 | 1 | [SliderTooltip](antd-slidertooltip.md) |
| 0.27 | 1 | [NzEmptySimple](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzemptysimple.md) |
| 0.27 | 1 | [ColorInputUnit](../tusen-ai-naive-ui/naive-ui-colorinputunit.md) |
| 0.28 | 1 | [RadioButton](antd-radiobutton.md) |
| 0.28 | 2 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/drawer/Drawer.tsx`
- Read on 2026-12-02
- Fingerprint `da8a76f4f121`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
