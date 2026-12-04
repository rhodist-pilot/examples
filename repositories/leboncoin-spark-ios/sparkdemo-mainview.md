---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Main/MainView.swift:MainView
name: MainView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 79.79
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.75
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - element-access
  - empty-state-handling
  - error-containment
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - style-overrides
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/AdaptativeStack/Illustration/AdaptativeStackIllustrationView.swift:AdaptativeStackIllustrationView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/FeatureToggle/View/FeatureTogglesView.swift:FeatureTogglesView
  - rhodist-pilot/primitives#apps/ssr-testing/app/primitive-merge/page.tsx:Page
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/raycast/sub-item.svelte:SubItem
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Elevation/DropShadow/DropShadowView.swift:DropShadowView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 8028fba37391
---

# MainView

[← all components](../../README.md) · 79.8 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MainView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MainView"]{1.000, 0.600, 0.750, 0.920, 1.000, 1.000, 1.000, 0.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 6 of 7 | 75% |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: otherTab. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: otherTab (slot). |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |

## What it renders

6 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TabView               1 styles
├─ ForEach
│  └─ ComponentsView  for each item
├─ IconographyView
├─ self
└─ OtherView
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ComponentsView](sparkdemo-componentsview.md) | — | 74.3 |
| [IconographyView](sparkdemo-iconographyview.md) | — | 72.8 |
| [OtherView](sparkdemo-otherview.md) | — | 65.7 |

## How it compares

```mermaid
quadrantChart
    title MainView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MainView: [0.93, 0.50] radius: 8, color: #1a7f37
    AdaptativeStackIllustrationView: [0.82, 0.43]
    FeatureTogglesView: [0.70, 0.39]
    Page: [0.45, 0.10]
    SubItem: [0.37, 0.19]
    DropShadowView: [0.35, 0.39]
    BorderView: [0.33, 0.39]
    TextFieldAddon: [0.16, 0.55]
    Combobox.SelectedItems: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) |
| 0.32 | 1 | [FeatureTogglesView](sparkdemo-featuretogglesview.md) |
| 0.33 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.33 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.33 | 1 | [DropShadowView](sparkdemo-dropshadowview.md) |
| 0.33 | 1 | [BorderView](sparkdemo-borderview.md) |
| 0.34 | 1 | [TextFieldAddon](sparkcomponenttextinput-textfieldaddon.md) |
| 0.34 | 1 | [Combobox.SelectedItems](../leboncoin-spark-web/spark-ui-components-combobox-selecteditems.md) |
| 0.34 | 3 | [DimsView](sparkdemo-dimsview.md), [ElevationView](sparkdemo-elevationview.md), [LayoutView](sparkdemo-layoutview.md) |
| 0.34 | 1 | [SparkDotsIndicator](sparkcomponentdotsindicator-sparkdotsindicator.md) |
| 0.35 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.35 | 1 | [CommonGroup](sparkcomponentselectioncontrols-commongroup.md) |
| 0.35 | 1 | [SparkButtonImage](sparkcomponentbutton-sparkbuttonimage.md) |
| 0.35 | 1 | [FileUploadComponentsView](sparkdemo-fileuploadcomponentsview.md) |
| 0.35 | 1 | [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) |
| 0.35 | 2 | [DateFieldDemo](../huntabyte-bits-ui/docs-datefielddemo.md), [TimeFieldDemo](../huntabyte-bits-ui/docs-timefielddemo.md) |
| 0.35 | 1 | [ComboboxDemoTransition](../huntabyte-bits-ui/docs-comboboxdemotransition.md) |
| 0.36 | 1 | [ToggleGroupItem](../radix-ui-primitives/radix-ui-react-toggle-group-togglegroupitem.md) |
| 0.36 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.36 | 3 | [DateField](../huntabyte-bits-ui/docs-datefield.md), [TooltipDemoSingleton](../huntabyte-bits-ui/docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](../huntabyte-bits-ui/docs-tooltipdemosingletonforcemount.md) |
| 0.36 | 1 | [DatePickerDemo](../huntabyte-bits-ui/docs-datepickerdemo.md) |
| 0.36 | 1 | [Legend](../tailwindlabs-headlessui/headlessui-react-legend.md) |
| 0.36 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.36 | 1 | [TooltipTetherRegistryTest](../sveltejs-kit/tests-tooltiptetherregistrytest.md) |
| 0.36 | 1 | [Menu.SubMenu](../ant-design-ant-design/antd-menu-submenu.md) |
| 0.36 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.36 | 1 | [RovingFocusGroup](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.36 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.36 | 1 | [TableHeaderRowRenderer](../leboncoin-spark-web/spark-ui-components-tableheaderrowrenderer.md) |
| 0.36 | 6 | [CalendarDemo](../huntabyte-bits-ui/docs-calendardemo.md), [CalendarDemoMax](../huntabyte-bits-ui/docs-calendardemomax.md), [CalendarDemoSelects](../huntabyte-bits-ui/docs-calendardemoselects.md), [PaginationDemo](../huntabyte-bits-ui/docs-paginationdemo.md), [PinInputDemo](../huntabyte-bits-ui/docs-pininputdemo.md), [RatingGroupDemo](../huntabyte-bits-ui/docs-ratinggroupdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Main/MainView.swift`
- Read on 2026-12-04
- Fingerprint `8028fba37391`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
