---
component: ant-design/ant-design#components/input/Input.tsx:Input
name: Input
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 79.96
dimensions:
  accessibility: 1
  api-design: 0.7321
  code-quality: 0.9684
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.1
  security: 1
  testing: 0.9385
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - changelog
  - component-description
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/float-button/FloatButton.tsx:FloatButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:IconButton
  - ant-design/ant-design#components/tabs/index.tsx:Tabs
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarClearButton
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectAllButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 701ec78b870e
---

# Input

[← all components](../../README.md) · 80.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Input"]{1.000, 1.000, 0.732, 0.143, 0.939, 0.500, 0.968, 1.000, 0.100, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 73% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 5 of 5 | 94% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 10%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: rootClassName, size, disabled, status, addonBefore, addonAfter, bordered, variant, classNames, styles. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: addonBefore (slot), addonAfter (slot). |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 10% | Every optional input can be left out without breaking the component. | Add defensive access for the 9 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input defaults | API Design | 13% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RcInput  onBlur onFocus
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RcInput | `@rc-component/input` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [FilterSearch](antd-filtersearch.md) | 59.8 |
| [ColorHexInput](antd-colorhexinput.md) | 60.9 |
| [OTPInput](antd-otpinput.md) | 68.0 |
| [Transfer.Search](antd-transfer-search.md) | 69.8 |
| [Input.Search](antd-input-search.md) | 70.8 |
| [Input.Password](antd-input-password.md) | 74.0 |

## How it compares

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Input: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatButton: [0.82, 0.10]
    IconButton: [0.27, 0.75]
    Tabs: [0.20, 0.20]
    Table.BulkBarClearButton +1 tied: [0.12, 0.38]
    List.Item: [0.10, 0.20]
    FilledIconButton +1 tied: [0.10, 0.75]
    OutlinedIconButton: [0.09, 0.78]
    Input.TextArea: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.34 | 1 | [IconButton](../leboncoin-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.34 | 1 | [Tabs](antd-tabs.md) |
| 0.35 | 2 | [Table.BulkBarClearButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.36 | 1 | [List.Item](antd-list-item.md) |
| 0.36 | 2 | [FilledIconButton](../leboncoin-spark-android/spark-fillediconbutton.md), [FilledTonalIconButton](../leboncoin-spark-android/spark-filledtonaliconbutton.md) |
| 0.36 | 1 | [OutlinedIconButton](../leboncoin-spark-android/spark-outlinediconbutton.md) |
| 0.36 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.36 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.37 | 1 | [Tag](antd-tag.md) |
| 0.37 | 1 | [Card](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.37 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.37 | 1 | [SparkButtonContrast](../leboncoin-spark-android/spark-sparkbuttoncontrast.md) |
| 0.37 | 1 | [DropdownMenuItem](../leboncoin-spark-android/spark-dropdownmenuitem.md) |
| 0.38 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.38 | 2 | [NormalCancelBtn](antd-normalcancelbtn.md), [NormalOkBtn](antd-normalokbtn.md) |
| 0.38 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.38 | 1 | [Input.Password](antd-input-password.md) |
| 0.38 | 1 | [Button.Group](antd-button-group.md) |
| 0.38 | 1 | [Steps](antd-components-steps-index-steps.md) |
| 0.39 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.39 | 2 | [SparkButtonPrimary](../leboncoin-spark-android/spark-sparkbuttonprimary.md), [SparkButtonSecondary](../leboncoin-spark-android/spark-sparkbuttonsecondary.md) |
| 0.39 | 1 | [Space](antd-space.md) |
| 0.39 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.39 | 1 | [Collapse](antd-collapse.md) |
| 0.39 | 1 | [Mentions](antd-mentions.md) |
| 0.39 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.39 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.39 | 1 | [Tab](../leboncoin-spark-android/spark-tab.md) |
| 0.39 | 1 | [Indicator](antd-indicator.md) |
| 0.39 | 1 | [SparkButtonAi](../leboncoin-spark-android/spark-sparkbuttonai.md) |
| 0.39 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.39 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.39 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.39 | 1 | [Slider](antd-slider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/input/Input.tsx`
- Read on 2026-12-02
- Fingerprint `701ec78b870e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
