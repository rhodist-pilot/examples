---
component: ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:Breadcrumb.Item
name: Breadcrumb.Item
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 74.34
dimensions:
  accessibility: null
  api-design: 0.7917
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.2222
  security: 0.8696
  testing: 0.6462
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - ant-design/ant-design#components/dropdown/dropdown-button.tsx:Dropdown.Button
  - ant-design/ant-design#components/menu/OverrideContext.tsx:OverrideProvider
  - ant-design/ant-design#components/float-button/BackTop.tsx:BackTop
  - ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:InternalBreadcrumbItem
  - ant-design/ant-design#components/tag/index.tsx:Tag
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: adafc4e430df
---

# Breadcrumb.Item

[← all components](../../README.md) · 74.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Breadcrumb.Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Breadcrumb.Item"]{1.000, 0.792, 0.143, 0.646, 0.500, 1.000, 1.000, 1.000, 0.222, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 79% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 65% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 22%, below threshold |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, href, menu, dropdownProps, dropdownIcon, onClick, className, style, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 22% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
InternalBreadcrumbItem  text from i18n
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) | — | 74.3 |

## How it compares

```mermaid
quadrantChart
    title Breadcrumb.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Breadcrumb.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown.Button: [0.82, 0.53]
    OverrideProvider: [0.71, 0.43]
    BackTop: [0.52, 0.46]
    InternalBreadcrumbItem: [0.43, 0.50]
    Tag: [0.16, 0.49]
    Button.Group: [0.11, 0.52]
    InputNumber: [0.09, 0.52]
    Indicator: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.22 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.24 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.25 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.28 | 1 | [Tag](antd-tag.md) |
| 0.29 | 1 | [Button.Group](antd-button-group.md) |
| 0.29 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.29 | 1 | [Indicator](antd-indicator.md) |
| 0.29 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.30 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.30 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.31 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.31 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.31 | 1 | [FileUpload.Trigger](../leboncoin-spark-web/spark-ui-components-fileupload-trigger.md) |
| 0.31 | 3 | [Combobox.Group](../leboncoin-spark-web/spark-ui-components-combobox-group.md), [Dropdown.Group](../leboncoin-spark-web/spark-ui-components-dropdown-group.md), [Select.Group](../leboncoin-spark-web/spark-ui-components-select-group.md) |
| 0.31 | 1 | [Tabs](antd-tabs.md) |
| 0.32 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.32 | 1 | [Result](antd-result.md) |
| 0.32 | 1 | [PurePanel · antd](antd-components-modal-purepanel-purepanel.md) |
| 0.32 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.32 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.32 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.32 | 1 | [List.Item](antd-list-item.md) |
| 0.33 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.33 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.33 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.33 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.33 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.33 | 1 | [Listy](antd-listy.md) |
| 0.33 | 1 | [CircularMeter.Label](../leboncoin-spark-web/spark-ui-components-circularmeter-label.md) |
| 0.33 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.33 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.33 | 1 | [PurePanel · antd](antd-components-popover-purepanel-purepanel.md) |
| 0.33 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.33 | 1 | [PermanentDrawerSheet](../leboncoin-spark-android/spark-permanentdrawersheet.md) |
| 0.34 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/breadcrumb/BreadcrumbItem.tsx`
- Read on 2026-12-02
- Fingerprint `adafc4e430df`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
