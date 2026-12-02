---
component: ant-design/ant-design#components/dropdown/dropdown-button.tsx:Dropdown.Button
name: Dropdown.Button
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 75.28
dimensions:
  accessibility: null
  api-design: 0.8429
  code-quality: 0.9474
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.3636
  security: 0.8696
  testing: 0.6462
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:Breadcrumb.Item
  - ant-design/ant-design#components/menu/OverrideContext.tsx:OverrideProvider
  - ant-design/ant-design#components/float-button/BackTop.tsx:BackTop
  - ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:InternalBreadcrumbItem
  - ant-design/ant-design#components/tag/index.tsx:Tag
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1100826d268e
---

# Dropdown.Button

[← all components](../../README.md) · 75.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dropdown.Button
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dropdown.Button"]{1.000, 0.843, 0.143, 0.646, 0.500, 0.947, 1.000, 1.000, 0.364, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 84% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 65% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 36%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: type, htmlType, danger, disabled, loading, onClick, icon, href, children, title, buttonsRender. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 36% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Space.Compact  text from prop
└─ Dropdown    text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Dropdown](antd-dropdown.md) | `./dropdown` | 71.0 |
| [Space.Compact](antd-space-compact.md) | `../space` | 73.2 |

## How it compares

```mermaid
quadrantChart
    title Dropdown.Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dropdown.Button: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb.Item: [0.82, 0.38]
    OverrideProvider: [0.79, 0.10]
    BackTop: [0.37, 0.21]
    InternalBreadcrumbItem: [0.20, 0.38]
    Tag: [0.18, 0.34]
    Announce: [0.14, 0.68]
    FormItemInput: [0.10, 0.28]
    InputNumber: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.21 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.29 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.32 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.32 | 1 | [Tag](antd-tag.md) |
| 0.33 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.34 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.34 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.34 | 1 | [Tabs](antd-tabs.md) |
| 0.35 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.35 | 1 | [Input.Search](antd-input-search.md) |
| 0.35 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.35 | 1 | [FileUpload.Trigger](../leboncoin-spark-web/spark-ui-components-fileupload-trigger.md) |
| 0.35 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.36 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.36 | 1 | [Suffix](../tusen-ai-naive-ui/naive-ui-suffix.md) |
| 0.36 | 1 | [TabsButton](../tusen-ai-naive-ui/naive-ui-tabsbutton.md) |
| 0.36 | 1 | [Collapse](antd-collapse.md) |
| 0.36 | 3 | [Combobox.Group](../leboncoin-spark-web/spark-ui-components-combobox-group.md), [Dropdown.Group](../leboncoin-spark-web/spark-ui-components-dropdown-group.md), [Select.Group](../leboncoin-spark-web/spark-ui-components-select-group.md) |
| 0.36 | 1 | [Menu.Item](antd-menu-item.md) |
| 0.36 | 1 | [FormItemLabel](antd-formitemlabel.md) |
| 0.36 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.36 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.36 | 1 | [PurePanel](antd-components-popover-purepanel-purepanel.md) |
| 0.37 | 1 | [Button.Group](antd-button-group.md) |
| 0.37 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.37 | 1 | [ButtonSingleSelect](../leboncoin-spark-android/spark-buttonsingleselect.md) |
| 0.37 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.37 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.37 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.37 | 2 | [Meter.Label](../leboncoin-spark-web/spark-ui-components-meter-label.md), [Progress.Label](../leboncoin-spark-web/spark-ui-components-progress-label.md) |
| 0.37 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.37 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.37 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.37 | 1 | [Menu.SubMenu](antd-menu-submenu.md) |
| 0.37 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/dropdown/dropdown-button.tsx`
- Read on 2026-12-02
- Fingerprint `1100826d268e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
