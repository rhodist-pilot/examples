---
component: leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/Deprecated/ChipView.swift:ChipView
name: ChipView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 74.36
dimensions:
  accessibility: null
  api-design: 0.5833
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 1
  resilience: 0.3333
  security: 1
  testing: 0.4154
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-documentation
  - input-naming
  - interaction-tests
  - null-tolerance
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkView.swift:TextLinkView
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/Deprecated/DividerView.swift:DividerView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ConfigurationItemView.swift:ConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ItemConfigurationView.swift:ItemConfigurationView
  - ant-design/ant-design#components/layout/layout.tsx:Layout.Content
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 476a974537d9
---

# ChipView

[← all components](../../README.md) · 74.4 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ChipView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ChipView"]{1.000, 0.583, 0.500, 0.415, 1.000, 1.000, 1.000, 0.333, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 58%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: action, alignment, icon, intent, theme, title, variant. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: action (event), icon (slot). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 1 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
self  when action is not provided
self  when action is provided
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ChipView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ChipView: [0.93, 0.50] radius: 8, color: #1a7f37
    TextLinkView: [0.82, 0.52]
    DividerView: [0.50, 0.63]
    ConfigurationItemView +1 tied: [0.25, 0.78]
    Layout.Content +2 tied: [0.18, 0.64]
    SparkDivider: [0.16, 0.67]
    ButtonView: [0.15, 0.32]
    RatingDisplayView: [0.10, 0.90]
    WaRelativeTime: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [TextLinkView](sparkcomponenttextlink-textlinkview.md) |
| 0.25 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.29 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.30 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.31 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.31 | 1 | [ButtonView](sparkcomponentbutton-buttonview.md) |
| 0.32 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.32 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.32 | 1 | [IconButtonView](sparkcomponentbutton-iconbuttonview.md) |
| 0.32 | 1 | [WaFormatDate](../shoelace-style-webawesome/awesome-me-webawesome-waformatdate.md) |
| 0.32 | 1 | [NzEmbedEmpty](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzembedempty.md) |
| 0.34 | 1 | [App](../tailwindlabs-headlessui/playground-vue-app.md) |
| 0.34 | 1 | [SparkButtonImage](sparkcomponentbutton-sparkbuttonimage.md) |
| 0.34 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |
| 0.34 | 1 | [IconView](sparkcomponenticon-iconview.md) |
| 0.35 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.35 | 1 | [TextFieldSideView](sparkdemo-textfieldsideview.md) |
| 0.35 | 1 | [Avatar.Group](../ant-design-ant-design/antd-avatar-group.md) |
| 0.35 | 1 | [FormFieldsProvider](../tailwindlabs-headlessui/headlessui-react-formfieldsprovider.md) |
| 0.35 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.35 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.35 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.35 | 1 | [PurePanel](../ant-design-ant-design/antd-components-popover-purepanel-purepanel.md) |
| 0.35 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.35 | 1 | [Form.Provider](../ant-design-ant-design/antd-form-provider.md) |
| 0.36 | 1 | [SparkIcon](sparkcomponenticon-sparkicon.md) |
| 0.36 | 1 | [GradientColorBar](../ant-design-ant-design/antd-gradientcolorbar.md) |
| 0.36 | 1 | [NzCountdown](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) |
| 0.36 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.36 | 1 | [SwitcherIconCom](../ant-design-ant-design/antd-switchericoncom.md) |
| 0.36 | 1 | [SparkCard](sparkcomponentcard-sparkcard.md) |
| 0.36 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.36 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.36 | 2 | [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md), [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md) |
| 0.36 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Chip/Sources/Core/View/Deprecated/ChipView.swift`
- Read on 2026-12-02
- Fingerprint `476a974537d9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
