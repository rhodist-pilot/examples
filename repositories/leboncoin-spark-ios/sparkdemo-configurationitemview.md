---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ConfigurationItemView.swift:ConfigurationItemView
name: ConfigurationItemView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 86.59
dimensions:
  accessibility: null
  api-design: 0.7333
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.4375
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 7
failing:
  - component-description
  - composed-content
  - element-access
  - input-defaults
  - input-documentation
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ItemConfigurationView.swift:ItemConfigurationView
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/SwiftUI/SparkDivider.swift:SparkDivider
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/Deprecated/DividerView.swift:DividerView
  - ant-design/ant-design#components/layout/layout.tsx:Layout.Content
  - ant-design/ant-design#components/layout/layout.tsx:Layout.Footer
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: f169d50b4e7c
---

# ConfigurationItemView

[← all components](../../README.md) · 86.6 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ConfigurationItemView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ConfigurationItemView"]{1.000, 0.733, 0.438, 0.920, 1.000, 1.000, 1.000, 1.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 73% |
| Documentation | 0.10 | 70% | 4 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: item, name, orientation, spacing. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [PickerConfigurationItemView](sparkdemo-pickerconfigurationitemview.md) | 69.3 |
| [OptionalPickerConfigurationItemView](sparkdemo-optionalpickerconfigurationitemview.md) | 72.3 |
| [SliderConfigurationItemView](sparkdemo-sliderconfigurationitemview.md) | 73.7 |
| [StepperConfigurationItemView](sparkdemo-stepperconfigurationitemview.md) | 76.1 |
| [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) | 78.8 |
| [TextFieldConfigurationItemView](sparkdemo-textfieldconfigurationitemview.md) | 79.3 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ItemConfigurationView](sparkdemo-itemconfigurationview.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ConfigurationItemView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ConfigurationItemView +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkDivider: [0.82, 0.38]
    DividerView: [0.46, 0.34]
    Layout.Content +2 tied: [0.20, 0.35]
    SparkProgressBar: [0.16, 0.58]
    RatingDisplayView: [0.15, 0.62]
    Snackbar: [0.13, 0.10]
    CommonGroup: [0.12, 0.38]
    WaRelativeTime: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.11 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.18 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.23 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.23 | 1 | [SparkProgressBar](sparkcomponentprogressbar-sparkprogressbar.md) |
| 0.23 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.24 | 1 | [Snackbar](sparkcomponentsnackbar-snackbar.md) |
| 0.24 | 1 | [CommonGroup](sparkcomponentselectioncontrols-commongroup.md) |
| 0.25 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.25 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.25 | 1 | [Legend](../tailwindlabs-headlessui/headlessui-react-legend.md) |
| 0.25 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.25 | 1 | [Table.Header](../leboncoin-spark-web/spark-ui-components-table-header.md) |
| 0.26 | 1 | [ToggleGroupItem](../radix-ui-primitives/radix-ui-react-toggle-group-togglegroupitem.md) |
| 0.26 | 1 | [Form.Provider](../ant-design-ant-design/antd-form-provider.md) |
| 0.26 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.27 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.27 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-react-popovergroup.md) |
| 0.27 | 4 | [AlertDialogPortal](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogportal.md), [ContextMenuPortal](../radix-ui-primitives/radix-ui-react-context-menu-contextmenuportal.md), [DropdownMenuPortal](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenuportal.md), [MenubarPortal](../radix-ui-primitives/radix-ui-react-menubar-menubarportal.md) |
| 0.27 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.27 | 1 | [SliderThumbProvider](../radix-ui-primitives/radix-ui-react-slider-sliderthumbprovider.md) |
| 0.27 | 1 | [MenubarMenu](../radix-ui-primitives/radix-ui-react-menubar-menubarmenu.md) |
| 0.27 | 1 | [RovingFocusGroup](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.27 | 4 | [CarouselImplementation](../leboncoin-spark-web/spark-carouselimplementation.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [ScrollingListImplementation](../leboncoin-spark-web/spark-scrollinglistimplementation.md) |
| 0.27 | 1 | [GradientColorBar](../ant-design-ant-design/antd-gradientcolorbar.md) |
| 0.27 | 1 | [DialogPortal](../radix-ui-primitives/radix-ui-react-dialog-dialogportal.md) |
| 0.27 | 3 | [TextareaGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-leadingicon.md), [TextareaGroup.TrailingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-trailingicon.md), [Upload](../react-component-upload/rc-component-upload-upload.md) |
| 0.27 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ConfigurationItemView.swift`
- Read on 2026-12-02
- Fingerprint `f169d50b4e7c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
