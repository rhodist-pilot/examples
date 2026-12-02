---
component: tusen-ai/naive-ui#src/image/src/ImageGroup.tsx:ImageGroup
name: ImageGroup
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 61.65
dimensions:
  accessibility: null
  api-design: 0.7736
  code-quality: 0.8579
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.3428
  resilience: 0.8889
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/image/src/ImagePreview.tsx:ImagePreview
  - tusen-ai/naive-ui#src/steps/src/Steps.tsx:Steps
  - tusen-ai/naive-ui#src/upload/src/UploadProgress.tsx:UploadProgress
  - ant-design/ant-design#components/slider/SliderTooltip.tsx:SliderTooltip
  - tusen-ai/naive-ui#src/color-picker/src/ColorInputUnit.tsx:ColorInputUnit
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 32f68ccdac2c
---

# ImageGroup

[← all components](../../README.md) · 61.6 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ImageGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ImageGroup"]{1.000, 0.774, 0.143, 0.000, 0.343, 0.858, 1.000, 0.889, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 77% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 34%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 86% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 89% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: srcList, current, defaultCurrent, show, defaultShow, onUpdateShow, onUpdate:show, onUpdateCurrent, onUpdate:current. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 136707 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Compressed bundle size | Performance | 44% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 21655 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Typed inputs | API Design | 44% | Every input declares its type. | Add types to every public input. Untyped: srcList, onUpdateShow, onUpdate:show, onUpdateCurrent, onUpdate:current. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Complexity | Code Quality | 50% | No function in the component is too complex to follow. | The most complex function scores 20 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/image/src/ImageGroup.tsx:186` | `no-unused-expressions` | error | Expected expression to be used |
| `src/image/src/ImageGroup.tsx:190` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NImagePreview
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NImagePreview | `./ImagePreview` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ImageGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ImageGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ImagePreview: [0.82, 0.47]
    Steps: [0.48, 0.65]
    UploadProgress: [0.28, 0.59]
    SliderTooltip: [0.24, 0.87]
    ColorInputUnit: [0.17, 0.46]
    NzTreeDropIndicator: [0.17, 0.90]
    Equation: [0.13, 0.51]
    NotificationProvider: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [ImagePreview](naive-ui-imagepreview.md) |
| 0.32 | 1 | [Steps](naive-ui-steps.md) |
| 0.33 | 1 | [UploadProgress](naive-ui-uploadprogress.md) |
| 0.33 | 1 | [SliderTooltip](../ant-design-ant-design/antd-slidertooltip.md) |
| 0.33 | 1 | [ColorInputUnit](naive-ui-colorinputunit.md) |
| 0.33 | 1 | [NzTreeDropIndicator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreedropindicator.md) |
| 0.34 | 1 | [Equation](naive-ui-equation.md) |
| 0.34 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.34 | 1 | [TransferList · naive-ui](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.35 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.35 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.35 | 1 | [MotionWrapper](naive-ui-motionwrapper.md) |
| 0.35 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.35 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.35 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.35 | 1 | [Countdown](naive-ui-countdown.md) |
| 0.35 | 1 | [VirtualList](naive-ui-virtuallist.md) |
| 0.35 | 1 | [AnchorAdapter](naive-ui-anchoradapter.md) |
| 0.35 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.35 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.35 | 1 | [FilterButton](naive-ui-filterbutton.md) |
| 0.35 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.35 | 1 | [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md) |
| 0.36 | 1 | [RadioGroupOption](../tailwindlabs-headlessui/headlessui-react-radiogroupoption.md) |
| 0.36 | 1 | [TsConfigProvider](naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.36 | 2 | [BodyCheckbox](naive-ui-bodycheckbox.md), [BodyRadio](naive-ui-bodyradio.md) |
| 0.36 | 1 | [DropdownGroup](naive-ui-dropdowngroup.md) |
| 0.36 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.36 | 1 | [CollapseTransition](naive-ui-collapsetransition.md) |
| 0.36 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.36 | 1 | [NavigationMenuItem](../mui-base-ui/base-ui-react-navigationmenuitem.md) |
| 0.36 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.36 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.36 | 1 | [Time](naive-ui-time.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/image/src/ImageGroup.tsx`
- Read on 2026-12-02
- Fingerprint `32f68ccdac2c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
