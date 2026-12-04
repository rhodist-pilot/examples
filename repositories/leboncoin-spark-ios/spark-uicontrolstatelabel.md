---
component: leboncoin/spark-ios#Modules/Common/Sources/Core/Control/UIView/UIControlStateLabel.swift:UIControlStateLabel
name: UIControlStateLabel
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 79.64
dimensions:
  accessibility: null
  api-design: 0.85
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.5952
  i18n: 0
  performance: 1
  resilience: 0.75
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - input-defaults
  - input-documentation
  - style-overrides
  - text-overflow-handling
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/FormField/Sources/Core/View/UIKit/FormFieldUIView.swift:A11YLabel
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementAvatar
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementButton
  - radix-ui/primitives#packages/react/label/src/label.tsx:Label
  - radix-ui/primitives#packages/react/visually-hidden/src/visually-hidden.tsx:VisuallyHidden
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: d41560c1dbca
---

# UIControlStateLabel

[← all components](../../README.md) · 79.6 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title UIControlStateLabel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["UIControlStateLabel"]{1.000, 0.850, 0.595, 0.580, 1.000, 1.000, 1.000, 0.000, 0.750, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 85% |
| Documentation | 0.10 | 70% | 4 of 6 | 60%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 33% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isText, textChanged, font, textColor. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UILabel
├─ UIColor
└─ UIColor
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title UIControlStateLabel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    UIControlStateLabel: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.82, 0.18]
    NzSkeletonElementAvatar +1 tied: [0.54, 0.30]
    Label +1 tied: [0.47, 0.30]
    DirectionProbe: [0.41, 0.10]
    ComboboxInternalDismissButton: [0.36, 0.19]
    NzSkeletonElementImage: [0.31, 0.22]
    NzSkeletonElementInput: [0.22, 0.30]
    FocusGuard: [0.08, 0.19]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [A11YLabel](spark-a11ylabel.md) |
| 0.22 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.22 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.22 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.22 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.22 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.23 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.23 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.23 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.23 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.24 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.24 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.25 | 1 | [UIControlStateImageView](spark-uicontrolstateimageview.md) |
| 0.25 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.26 | 1 | [NzStatisticContentValue](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.26 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.26 | 1 | [P](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.26 | 1 | [TableSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableselectioncheckbox.md) |
| 0.26 | 1 | [TextComposable · spark](../leboncoin-spark-android/spark-textcomposable.md) |
| 0.26 | 1 | [FormItemLabel](../ant-design-ant-design/antd-formitemlabel.md) |
| 0.26 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.27 | 1 | [PriceTag](../acme-storefront/fixture-installed-storefront-pricetag.md) |
| 0.27 | 1 | [TextComposable · spark-catalog](../leboncoin-spark-android/spark-catalog-textcomposable.md) |
| 0.27 | 1 | [SingleNumber](../ant-design-ant-design/antd-singlenumber.md) |
| 0.27 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.27 | 1 | [AvatarFallback](../radix-ui-primitives/radix-ui-react-avatar-avatarfallback.md) |
| 0.27 | 1 | [CollapseTransition](../tusen-ai-naive-ui/naive-ui-collapsetransition.md) |
| 0.27 | 1 | [Ellipsis](../tusen-ai-naive-ui/naive-ui-ellipsis.md) |
| 0.27 | 1 | [GradientColorBar](../ant-design-ant-design/antd-gradientcolorbar.md) |
| 0.27 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.27 | 1 | [MultipleContent](../react-component-select/rc-component-select-multiplecontent.md) |
| 0.28 | 1 | [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) |
| 0.28 | 1 | [NavHostSpark](../leboncoin-spark-android/spark-catalog-navhostspark.md) |
| 0.28 | 1 | [FieldRoot](../mui-base-ui/base-ui-react-fieldroot.md) |
| 0.28 | 1 | [StatisticNumber](../ant-design-ant-design/antd-statisticnumber.md) |
| 0.28 | 1 | [Progress](../ant-design-ant-design/antd-components-spin-indicator-progress-progress.md) |
| 0.28 | 2 | [ComboboxItem](../mui-base-ui/base-ui-react-comboboxitem.md), [SelectContent](../react-component-select/rc-component-select-selectcontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Common/Sources/Core/Control/UIView/UIControlStateLabel.swift`
- Read on 2026-12-04
- Fingerprint `d41560c1dbca`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
