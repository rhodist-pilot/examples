---
component: tusen-ai/naive-ui#src/back-top/src/BackTop.tsx:BackTop
name: BackTop
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 66.37
dimensions:
  accessibility: 1
  api-design: 0.6857
  code-quality: 0.8874
  composition: 0.25
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8156
  resilience: 0.8
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - ssr-compatibility
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/affix/src/Affix.tsx:Affix
  - tusen-ai/naive-ui#src/timeline/src/Timeline.tsx:Timeline
  - tusen-ai/naive-ui#src/tabs/src/TabPane.tsx:TabPane
  - tusen-ai/naive-ui#src/message/src/MessageProvider.tsx:MessageProvider
  - NG-ZORRO/ng-zorro-antd#components/slider/track.component.ts:NzSliderTrack
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 720f4a0df164
---

# BackTop

[← all components](../../README.md) · 66.4 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title BackTop
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BackTop"]{1.000, 1.000, 0.686, 0.143, 0.000, 0.816, 0.887, 1.000, 0.800, 0.250, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 69%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 7 of 8 | 89% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 80% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, right, bottom, to, visibilityHeight, listenTo, onUpdate:show, target, onShow, onHide. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 20% | Every input declares its type. | Add types to every public input. Untyped: show, right, bottom, to, listenTo, target, onShow, onHide. |
| Complexity | Code Quality | 30% | No function in the component is too complex to follow. | The most complex function scores 24 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div               aria-hidden="true"
└─ VLazyTeleport
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| VLazyTeleport | `vueuc` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title BackTop
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BackTop: [0.93, 0.50] radius: 8, color: #1a7f37
    Affix: [0.82, 0.45]
    Timeline: [0.55, 0.61]
    TabPane: [0.47, 0.33]
    MessageProvider: [0.34, 0.45]
    NzSliderTrack: [0.15, 0.90]
    Grid: [0.12, 0.45]
    Overlay: [0.08, 0.31]
    CascaderSubmenu: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [Affix](naive-ui-affix.md) |
| 0.33 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.33 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.34 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.34 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.34 | 1 | [Grid](naive-ui-grid.md) |
| 0.35 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.35 | 1 | [CascaderSubmenu](naive-ui-cascadersubmenu.md) |
| 0.35 | 1 | [Col](naive-ui-col.md) |
| 0.35 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.35 | 1 | [SparkAdaptiveUIStackView](../leboncoin-spark-ios/spark-sparkadaptiveuistackview.md) |
| 0.35 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.35 | 1 | [DividerSeparatorUIView](../leboncoin-spark-ios/spark-dividerseparatoruiview.md) |
| 0.35 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.35 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.35 | 1 | [RatingStarUIView](../leboncoin-spark-ios/spark-ratingstaruiview.md) |
| 0.35 | 1 | [UploadFileList](naive-ui-uploadfilelist.md) |
| 0.35 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.35 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.35 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.35 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.35 | 1 | [ButtonUIImageView](../leboncoin-spark-ios/spark-buttonuiimageview.md) |
| 0.35 | 1 | [Steps](naive-ui-steps.md) |
| 0.35 | 1 | [LayoutFooter](naive-ui-layoutfooter.md) |
| 0.35 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.35 | 1 | [RadioButtonToggleUIView](../leboncoin-spark-ios/spark-radiobuttontoggleuiview.md) |
| 0.36 | 1 | [NIconWrapper](naive-ui-niconwrapper.md) |
| 0.36 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.36 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.36 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.36 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.36 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.36 | 2 | [FileUpload.Context](../leboncoin-spark-web/spark-ui-components-fileupload-context.md), [FormField.Control](../leboncoin-spark-web/spark-ui-components-formfield-control.md) |
| 0.36 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.36 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/back-top/src/BackTop.tsx`
- Read on 2026-12-02
- Fingerprint `720f4a0df164`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
