---
component: tusen-ai/naive-ui#src/color-picker/src/Pallete.tsx:Pallete
name: Pallete
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 62.35
dimensions:
  accessibility: null
  api-design: 0.7778
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8182
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semver-compliance
  - ssr-compatibility
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/color-picker/src/AlphaSlider.tsx:AlphaSlider
  - tusen-ai/naive-ui#src/color-picker/src/HueSlider.tsx:HueSlider
  - tusen-ai/naive-ui#src/legacy-grid/src/Col.tsx:Col
  - tusen-ai/naive-ui#src/dropdown/src/DropdownDivider.tsx:DropdownDivider
  - tusen-ai/naive-ui#src/cascader/src/CascaderSubmenu.tsx:CascaderSubmenu
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d87caaff52ae
---

# Pallete

[← all components](../../README.md) · 62.4 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Pallete
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Pallete"]{1.000, 0.778, 0.143, 0.000, 0.818, 1.000, 1.000, 0.667, 0.375, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 78% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, rgba, displayedHue, displayedSv, onUpdateSV, onComplete. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'displayedSv', 'onUpdateSV', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 33% | Every input declares its type. | Add types to every public input. Untyped: rgba, displayedSv, onUpdateSV, onComplete. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
├─ div
└─ div     conditionally rendered
   └─ div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Pallete
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Pallete: [0.93, 0.50] radius: 8, color: #1a7f37
    AlphaSlider: [0.82, 0.52]
    HueSlider: [0.73, 0.52]
    Col: [0.17, 0.72]
    DropdownDivider: [0.16, 0.90]
    CascaderSubmenu: [0.15, 0.25]
    ColorPickerSwatches: [0.13, 0.18]
    DropdownRenderOption: [0.09, 0.30]
    ToggleBar: [0.08, 0.78]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [AlphaSlider](naive-ui-alphaslider.md) |
| 0.18 | 1 | [HueSlider](naive-ui-hueslider.md) |
| 0.23 | 1 | [Col](naive-ui-col.md) |
| 0.23 | 1 | [DropdownDivider](naive-ui-dropdowndivider.md) |
| 0.23 | 1 | [CascaderSubmenu](naive-ui-cascadersubmenu.md) |
| 0.23 | 1 | [ColorPickerSwatches](naive-ui-colorpickerswatches.md) |
| 0.23 | 1 | [DropdownRenderOption](naive-ui-dropdownrenderoption.md) |
| 0.24 | 1 | [ToggleBar](naive-ui-togglebar.md) |
| 0.24 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.24 | 1 | [MenuDivider](naive-ui-menudivider.md) |
| 0.24 | 1 | [Wave](naive-ui-wave.md) |
| 0.24 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.24 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.24 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.24 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.25 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.25 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.25 | 1 | [NIconWrapper](naive-ui-niconwrapper.md) |
| 0.25 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.25 | 1 | [Result](naive-ui-result.md) |
| 0.25 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.25 | 1 | [Message](naive-ui-message.md) |
| 0.25 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.25 | 1 | [Row](naive-ui-row.md) |
| 0.25 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.25 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.25 | 1 | [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.26 | 1 | [ToggleButton](naive-ui-togglebutton.md) |
| 0.26 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.26 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.26 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.26 | 4 | [A](naive-ui-a.md), [InputGroup](naive-ui-inputgroup.md), [LayoutHeader](naive-ui-layoutheader.md), [UploadDragger](naive-ui-uploaddragger.md) |
| 0.26 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.26 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.26 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.26 | 1 | [MainTable](naive-ui-maintable.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/color-picker/src/Pallete.tsx`
- Read on 2026-12-02
- Fingerprint `d87caaff52ae`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
