---
component: rhodist-pilot/primitives#apps/ssr-testing/app/slider/page.tsx:Page
name: Page
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 39.03
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 0.5
  documentation: 0
  i18n: null
  performance: 0.8571
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.21
  versioning: null
findings: 13
failing:
  - changelog
  - color-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - no-known-vulnerabilities
  - state-coverage
  - style-overrides
  - test-existence
  - theme-compatibility
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/nav-progress-bar/nav-progress-bar.component.ts:NavProgressBar
  - rhodist-pilot/primitives#apps/ssr-testing/app/scroll-area/page.tsx:Page
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerTrackView.swift:ProgressTrackerTrackView
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderThumbProvider
  - leboncoin/spark-web#packages/components/src/meter/MeterTrack.tsx:Meter.Track
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 0ff26fbe750e
---

# Page

[← all components](../../README.md) · 39.0 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Page"]{0.210, 0.500, 0.000, 0.000, 0.857, 1.000, 0.500, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 21%, below threshold |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

4 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Slider.Root         5 styles, 5 hardcoded
├─ Slider.Track     3 styles, 3 hardcoded
│  └─ Slider.Range  3 styles, 3 hardcoded
├─ Slider.Thumb     4 styles, 4 hardcoded
└─ Slider.Thumb     4 styles, 4 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Slider.Root** — 5 hardcoded style values that could come from design tokens.
- (~) **Slider.Track** — 3 hardcoded style values that could come from design tokens.
- (~) **Slider.Range** — 3 hardcoded style values that could come from design tokens.
- (~) **Slider.Thumb** — 4 hardcoded style values that could come from design tokens.
- (~) **Slider.Thumb** — 4 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Slider.Range | `radix-ui` | _not audited_ |
| Slider.Root | `radix-ui` | _not audited_ |
| [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) | `radix-ui` | 76.5 |
| [Slider.Track](../leboncoin-spark-web/spark-ui-components-slider-track.md) | `radix-ui` | 71.6 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Page · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    NavProgressBar: [0.82, 0.70]
    Page · repo/ssr-testing: [0.70, 0.51]
    ProgressTrackerTrackView: [0.55, 0.90]
    SliderThumbProvider: [0.19, 0.73]
    Meter.Track: [0.15, 0.80]
    Page · repo/ssr-testing: [0.09, 0.65]
    Page · repo/ssr-testing +1 tied: [0.08, 0.65]
    ScrollAreaCorner: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.17 | 1 | [ProgressTrackerTrackView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackertrackview.md) |
| 0.20 | 1 | [SliderThumbProvider](../radix-ui-primitives/radix-ui-react-slider-sliderthumbprovider.md) |
| 0.20 | 1 | [Meter.Track](../leboncoin-spark-web/spark-ui-components-meter-track.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.20 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.20 | 1 | [ScrollAreaCorner](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareacorner.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.21 | 4 | [CarouselImplementation](../leboncoin-spark-web/spark-carouselimplementation.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [ScrollingListImplementation](../leboncoin-spark-web/spark-scrollinglistimplementation.md) |
| 0.21 | 3 | [TextareaGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-leadingicon.md), [TextareaGroup.TrailingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-trailingicon.md), [Upload](../react-component-upload/rc-component-upload-upload.md) |
| 0.21 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.21 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.21 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.21 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.21 | 1 | [GradientColorBar](../ant-design-ant-design/antd-gradientcolorbar.md) |
| 0.21 | 3 | [CheckboxProvider](../radix-ui-primitives/radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](../radix-ui-primitives/radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](../radix-ui-primitives/radix-ui-react-switch-switchprovider.md) |
| 0.21 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-hover-card-page-page.md) |
| 0.22 | 1 | [FieldRoot](../mui-base-ui/base-ui-react-fieldroot.md) |
| 0.22 | 1 | [Form.Provider](../ant-design-ant-design/antd-form-provider.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |
| 0.22 | 1 | [FileUploadPreviewWebViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewwebviewer.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-form-page-page.md) |
| 0.22 | 2 | [ComboboxItem](../mui-base-ui/base-ui-react-comboboxitem.md), [SelectContent](../react-component-select/rc-component-select-selectcontent.md) |
| 0.22 | 1 | [NPerformantEllipsis](../tusen-ai-naive-ui/naive-ui-nperformantellipsis.md) |
| 0.22 | 1 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/slider/page.tsx`
- Read on 2026-12-02
- Fingerprint `0ff26fbe750e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
