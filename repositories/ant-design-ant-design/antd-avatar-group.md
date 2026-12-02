---
component: ant-design/ant-design#components/avatar/AvatarGroup.tsx:Avatar.Group
name: Avatar.Group
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 73.08
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1667
  i18n: 1
  performance: 0.5
  resilience: 0.0833
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 1
findings: 10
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
similar:
  - ant-design/ant-design#components/button/ButtonGroup.tsx:Button.Group
  - ant-design/ant-design#components/spin/Indicator/index.tsx:Indicator
  - ant-design/ant-design#components/descriptions/Cell.tsx:Cell
  - huntabyte/bits-ui#docs/src/lib/components/demo-container.svelte:DemoContainer
  - timolins/react-hot-toast#src/components/toast-bar.tsx:ToastBar
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 15b04f69a0af
---

# Avatar.Group

[← all components](../../README.md) · 73.1 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Avatar.Group
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Avatar.Group"]{1.000, 0.800, 0.167, 0.500, 0.500, 1.000, 1.000, 1.000, 0.083, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 17%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 8%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 8% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, rootClassName, children, style, prefixCls, maxCount, maxStyle, maxPopoverPlacement, maxPopoverTrigger, max, shape. |
| Missing optional inputs | Resilience & Error Handling | 8% | Every optional input can be left out without breaking the component. | Add defensive access for the 11 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
AvatarContextProvider
└─ div                 text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AvatarContextProvider | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Avatar.Group
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Avatar.Group: [0.93, 0.50] radius: 8, color: #1a7f37
    Button.Group: [0.82, 0.56]
    Indicator: [0.64, 0.16]
    Cell: [0.56, 0.54]
    DemoContainer: [0.50, 0.22]
    ToastBar: [0.16, 0.10]
    Carousel: [0.11, 0.60]
    CollapsePanel: [0.09, 0.58]
    Layout.Content +2 tied: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [Button.Group](antd-button-group.md) |
| 0.27 | 1 | [Indicator](antd-indicator.md) |
| 0.27 | 1 | [Cell](antd-cell.md) |
| 0.28 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.30 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.30 | 1 | [Carousel](antd-carousel.md) |
| 0.30 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.30 | 3 | [Layout.Content](antd-layout-content.md), [Layout.Footer](antd-layout-footer.md), [Layout.Header](antd-layout-header.md) |
| 0.31 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.31 | 1 | [PurePanel](antd-components-notification-purepanel-purepanel.md) |
| 0.31 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.31 | 1 | [Space](antd-space.md) |
| 0.32 | 1 | [Segmented](antd-segmented.md) |
| 0.32 | 5 | [DismissibleDrawerSheet](../leboncoin-spark-android/spark-dismissibledrawersheet.md), [ModalDrawerSheet](../leboncoin-spark-android/spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](../leboncoin-spark-android/spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](../leboncoin-spark-android/spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](../leboncoin-spark-android/spark-sparkpermanentdrawersheet.md) |
| 0.32 | 1 | [ConfiguredCard](../leboncoin-spark-android/spark-catalog-configuredcard.md) |
| 0.32 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.32 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.32 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.33 | 2 | [ListItem](../leboncoin-spark-android/spark-listitem.md), [SparkListItem](../leboncoin-spark-android/spark-sparklistitem.md) |
| 0.33 | 1 | [NoCompactStyle](antd-nocompactstyle.md) |
| 0.33 | 1 | [App](antd-app.md) |
| 0.33 | 1 | [PermanentDrawerSheet](../leboncoin-spark-android/spark-permanentdrawersheet.md) |
| 0.33 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.33 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.33 | 1 | [RatingDisplayView](../leboncoin-spark-ios/sparkcomponentrating-ratingdisplayview.md) |
| 0.33 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.33 | 1 | [ConfiguredHighlightedCard](../leboncoin-spark-android/spark-catalog-configuredhighlightedcard.md) |
| 0.33 | 1 | [Circle](antd-circle.md) |
| 0.33 | 1 | [SparkTag](../leboncoin-spark-android/spark-sparktag.md) |
| 0.33 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.33 | 1 | [FormItemLabel](antd-formitemlabel.md) |
| 0.33 | 1 | [Menu.Divider](antd-menu-divider.md) |
| 0.33 | 1 | [Vertical](../leboncoin-spark-android/spark-vertical.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/avatar/AvatarGroup.tsx`
- Read on 2026-12-02
- Fingerprint `15b04f69a0af`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
