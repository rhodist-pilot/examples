---
component: react-component/tabs#es/TabPanelList/TabPane.js:TabPane
name: TabPane
repository: react-component/tabs
origin: installed
owner: yiminghe@gmail.com
ownerSource: manifest
version: 2.0.0
score: 63.73
dimensions:
  accessibility: 0.75
  api-design: 0.6
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.4524
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/collapse#es/PanelContent.js:PanelContent
  - ant-design/x#es/attachments/SilentUploader.js:SilentUploader
  - ant-design/ant-design#components/splitter/Panel.tsx:InternalPanel
  - acme/design-system#feature-vue-compound/src/Tabs/Tabs.ts:TabPanel
  - mui/base-ui#drawer/viewport/DrawerViewport.mjs:DrawerViewport
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 106363a17c03
---

# TabPane

[← all components](../../README.md) · 63.7 · react · react-component/tabs

**Author:** <yiminghe@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title TabPane
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TabPane"]{0.750, 1.000, 0.600, 0.214, 0.000, 0.452, 1.000, 1.000, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 4 · 1 could not be checked | 75%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 45%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, id, active, tabKey, children. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'style', 'id', 'active', 'tabKey', 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, style, id, active, tabKey, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div          text from prop  ·  role="tabpanel"  ·  aria-labelledby="(dynamic)"  ·  aria-hidden="(dynamic)"
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TabPane
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabPane: [0.93, 0.50] radius: 8, color: #1a7f37
    PanelContent: [0.82, 0.41]
    SilentUploader: [0.67, 0.46]
    InternalPanel: [0.50, 0.64]
    TabPanel: [0.43, 0.90]
    DrawerViewport: [0.39, 0.49]
    StepIcon: [0.26, 0.50]
    TabsIndicator: [0.13, 0.57]
    GroupHeaderWithRef: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.25 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.26 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.27 | 1 | [TabPanel](../acme-design-system/fixture-feature-vue-compound-tabpanel.md) |
| 0.27 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.28 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.29 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.29 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.29 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.29 | 1 | [SubMenuList](../react-component-menu/rc-component-menu-submenulist.md) |
| 0.29 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.30 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.30 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |
| 0.30 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.30 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.30 | 2 | [CircularMeter.Value](../leboncoin-spark-web/spark-ui-components-circularmeter-value.md), [Progress.Value](../leboncoin-spark-web/spark-ui-components-progress-value.md) |
| 0.30 | 2 | [ToastDescription](../mui-base-ui/base-ui-react-toastdescription.md), [ToastTitle](../mui-base-ui/base-ui-react-toasttitle.md) |
| 0.30 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.30 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.30 | 1 | [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) |
| 0.30 | 1 | [CircularMeter.Label](../leboncoin-spark-web/spark-ui-components-circularmeter-label.md) |
| 0.30 | 9 | [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md), [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md), [DialogViewport](../mui-base-ui/base-ui-react-dialogviewport.md), [MenuViewport](../mui-base-ui/base-ui-react-menuviewport.md), [MeterValue](../mui-base-ui/base-ui-react-metervalue.md), [PopoverViewport](../mui-base-ui/base-ui-react-popoverviewport.md) and 3 more |
| 0.31 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.31 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.31 | 1 | [Placeholder](../ant-design-x/ant-design-x-placeholder.md) |
| 0.31 | 1 | [Label.RequiredIndicator](../leboncoin-spark-web/spark-ui-components-label-requiredindicator.md) |
| 0.31 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.31 | 1 | [Dropdown.Popover](../leboncoin-spark-web/spark-ui-components-dropdown-popover.md) |
| 0.31 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/TabPanelList/TabPane.js`
- Read on 2026-12-02
- Fingerprint `106363a17c03`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
