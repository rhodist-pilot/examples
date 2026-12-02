---
component: ant-design/ant-design#components/app/App.tsx:App
name: App
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 79.01
dimensions:
  accessibility: null
  api-design: 0.8667
  code-quality: 0.9842
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.3333
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/badge/ScrollNumber.tsx:ScrollNumber
  - ant-design/ant-design#components/button/ButtonGroup.tsx:Button.Group
  - ant-design/ant-design#components/collapse/CollapsePanel.tsx:CollapsePanel
  - ant-design/x#es/attachments/SilentUploader.js:SilentUploader
  - mui/base-ui#drawer/viewport/DrawerViewport.mjs:DrawerViewport
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: db3193b3903f
---

# App

[← all components](../../README.md) · 79.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title App
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["App"]{1.000, 0.867, 0.143, 0.800, 0.500, 0.984, 1.000, 1.000, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 87% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 80% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 98% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: style, className, rootClassName, prefixCls, children, component. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
AppContext.Provider
└─ AppConfigContext.Provider
   └─ Component               text from prop
      └─ children             text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AppConfigContext.Provider | `./context` | _not audited_ |
| AppContext.Provider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title App
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    App: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollNumber: [0.82, 0.43]
    Button.Group: [0.45, 0.40]
    CollapsePanel: [0.19, 0.42]
    SilentUploader: [0.16, 0.13]
    DrawerViewport: [0.15, 0.11]
    LocaleProvider: [0.14, 0.32]
    Indicator: [0.11, 0.10]
    Row: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.26 | 1 | [Button.Group](antd-button-group.md) |
| 0.28 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.28 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.28 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.28 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.28 | 1 | [Indicator](antd-indicator.md) |
| 0.29 | 1 | [Row](antd-components-grid-row-row.md) |
| 0.30 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.30 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.30 | 1 | [Circle](antd-circle.md) |
| 0.30 | 1 | [DialogPanel](../tailwindlabs-headlessui/headlessui-vue-dialogpanel.md) |
| 0.30 | 2 | [CircularMeter.Value](../leboncoin-spark-web/spark-ui-components-circularmeter-value.md), [Progress.Value](../leboncoin-spark-web/spark-ui-components-progress-value.md) |
| 0.30 | 3 | [Combobox.Group](../leboncoin-spark-web/spark-ui-components-combobox-group.md), [Dropdown.Group](../leboncoin-spark-web/spark-ui-components-dropdown-group.md), [Select.Group](../leboncoin-spark-web/spark-ui-components-select-group.md) |
| 0.30 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.30 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.30 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.30 | 1 | [MotionWrapper](antd-motionwrapper.md) |
| 0.30 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.30 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.30 | 1 | [SizeContextProvider](antd-sizecontextprovider.md) |
| 0.30 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.30 | 1 | [IconWrapper](antd-iconwrapper.md) |
| 0.30 | 1 | [Table.Header](../leboncoin-spark-web/spark-ui-components-table-header.md) |
| 0.31 | 1 | [NzMenuGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenugroup.md) |
| 0.31 | 1 | [FileUpload.Trigger](../leboncoin-spark-web/spark-ui-components-fileupload-trigger.md) |
| 0.31 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.31 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.31 | 1 | [DisabledContextProvider](antd-disabledcontextprovider.md) |
| 0.31 | 2 | [HoverCardPortal](../radix-ui-primitives/radix-ui-react-hover-card-hovercardportal.md), [MenuPortal](../radix-ui-primitives/radix-ui-react-menu-menuportal.md) |
| 0.31 | 1 | [Carousel](antd-carousel.md) |
| 0.31 | 1 | [DialogOverlay](../tailwindlabs-headlessui/headlessui-vue-dialogoverlay.md) |
| 0.31 | 1 | [Listy](antd-listy.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/app/App.tsx`
- Read on 2026-12-02
- Fingerprint `db3193b3903f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
