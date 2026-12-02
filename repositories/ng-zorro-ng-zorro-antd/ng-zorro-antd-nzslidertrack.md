---
component: NG-ZORRO/ng-zorro-antd#components/slider/track.component.ts:NzSliderTrack
name: NzSliderTrack
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 76.57
dimensions:
  accessibility: null
  api-design: 0.8667
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8754
  resilience: 1
  security: 1
  testing: 0.48
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/timeline/src/Timeline.tsx:Timeline
  - tusen-ai/naive-ui#src/affix/src/Affix.tsx:Affix
  - tusen-ai/naive-ui#src/message/src/MessageProvider.tsx:MessageProvider
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabGroupDefaults.kt:Indicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabRowDefaults.kt:Indicator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 81810c062247
---

# NzSliderTrack

[← all components](../../README.md) · 76.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSliderTrack
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzSliderTrack"]{1.000, 0.867, 0.000, 0.480, 0.875, 0.938, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 87% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 48%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: offset, reverse, dir, length, vertical, included. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: vertical, included. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSliderTrack
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSliderTrack: [0.93, 0.50] radius: 8, color: #1a7f37
    Timeline: [0.82, 0.34]
    Affix: [0.72, 0.25]
    MessageProvider: [0.68, 0.25]
    Indicator · spark +1 tied: [0.46, 0.56]
    Col · naive-ui: [0.39, 0.27]
    Separator: [0.23, 0.69]
    NIconWrapper: [0.11, 0.39]
    CascaderSubmenu: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.12 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.12 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.14 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.14 | 1 | [Col · naive-ui](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.15 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.16 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.16 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.17 | 1 | [GridItem](../tusen-ai-naive-ui/naive-ui-griditem.md) |
| 0.17 | 1 | [Spin](../tusen-ai-naive-ui/naive-ui-spin.md) |
| 0.17 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.17 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.17 | 1 | [Badge](../tusen-ai-naive-ui/naive-ui-badge.md) |
| 0.17 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.18 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.18 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.18 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.19 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.19 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.20 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.20 | 1 | [Steps](../tusen-ai-naive-ui/naive-ui-steps.md) |
| 0.20 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.20 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.20 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.20 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.21 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.21 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.21 | 1 | [Col · antd](../ant-design-ant-design/antd-col.md) |
| 0.21 | 1 | [SparkAdaptiveUIStackView](../leboncoin-spark-ios/spark-sparkadaptiveuistackview.md) |
| 0.21 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.21 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.21 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.21 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.21 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.21 | 2 | [MenuLabel](../radix-ui-primitives/radix-ui-react-menu-menulabel.md), [ProgressIndicator](../radix-ui-primitives/radix-ui-react-progress-progressindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/slider/track.component.ts`
- Read on 2026-12-02
- Fingerprint `81810c062247`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
