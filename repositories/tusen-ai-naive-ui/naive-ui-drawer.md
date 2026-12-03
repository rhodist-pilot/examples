---
component: tusen-ai/naive-ui#src/drawer/src/Drawer.tsx:Drawer
name: Drawer
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 56.78
dimensions:
  accessibility: null
  api-design: 0.6309
  code-quality: 0.7478
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.8462
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.2222
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - deprecation-hygiene
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/modal/src/Modal.tsx:Modal
  - tusen-ai/naive-ui#src/popover/src/PopoverBody.tsx:PopoverBody
  - tusen-ai/naive-ui#src/drawer/src/DrawerBodyWrapper.tsx:DrawerBodyWrapper
  - tusen-ai/naive-ui#src/image/src/ImageGroup.tsx:ImageGroup
  - tusen-ai/naive-ui#src/virtual-list/src/VirtualList.tsx:VirtualList
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 38797c23b960
---

# Drawer

[← all components](../../README.md) · 56.8 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Drawer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Drawer"]{1.000, 0.631, 0.143, 0.000, 0.500, 0.748, 1.000, 0.846, 0.375, 0.222, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 75% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 85% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 1 of 3 | 22%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Deprecations | Versioning & Stability | 0% | Every deprecated input is marked as deprecated and says what to use instead. | Annotate deprecated inputs and include migration guidance naming what to use instead: drawerStyle. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 39 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, width, height, placement, maskClosable, showMask, to, displayDirective, nativeScrollbar, zIndex, onMaskClick, scrollbarProps, contentClass, contentStyle, trapFocus, onEsc, autoFocus, closeOnEsc, blockScroll, maxWidth, maxHeight, minWidth, minHeight, resizable, defaultWidth, defaultHeight, onUpdateWidth, onUpdateHeight, onUpdate:width, onUpdate:height, onUpdate:show, onUpdateShow, onAfterEnter, onAfterLeave, drawerStyle, drawerClass, target, onShow, onHide. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 10% | No function in the component is too complex to follow. | The most complex function scores 28 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Typed inputs | API Design | 38% | Every input declares its type. | Add types to every public input. Untyped: width, height, placement, showMask, to, displayDirective, onMaskClick, scrollbarProps, contentStyle, onEsc, defaultWidth, defaultHeight, onUpdateWidth, onUpdateHeight, onUpdate:width, onUpdate:height, onUpdate:show, onUpdateShow, onAfterEnter, onAfterLeave, drawerStyle, target, onShow, onHide. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 15% | Raw bundle is 82680 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/drawer/src/Drawer.tsx:392` | `jsx-a11y/no-autofocus` | error | The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
VLazyTeleport
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| VLazyTeleport | `vueuc` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Drawer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Drawer: [0.93, 0.50] radius: 8, color: #1a7f37
    Modal: [0.82, 0.37]
    PopoverBody: [0.76, 0.49]
    DrawerBodyWrapper: [0.75, 0.47]
    ImageGroup: [0.70, 0.84]
    VirtualList: [0.35, 0.90]
    ColorPicker: [0.30, 0.37]
    Skeleton: [0.24, 0.84]
    ImagePreview: [0.08, 0.71]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [Modal](naive-ui-modal.md) |
| 0.46 | 1 | [PopoverBody](naive-ui-popoverbody.md) |
| 0.46 | 1 | [DrawerBodyWrapper](naive-ui-drawerbodywrapper.md) |
| 0.46 | 1 | [ImageGroup](naive-ui-imagegroup.md) |
| 0.48 | 1 | [VirtualList](naive-ui-virtuallist.md) |
| 0.48 | 1 | [ColorPicker](naive-ui-colorpicker.md) |
| 0.48 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.49 | 1 | [ImagePreview](naive-ui-imagepreview.md) |
| 0.50 | 1 | [Carousel](naive-ui-carousel.md) |
| 0.50 | 1 | [DynamicTags](naive-ui-dynamictags.md) |
| 0.50 | 1 | [Time](naive-ui-time.md) |
| 0.50 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.51 | 1 | [Menu](naive-ui-menu.md) |
| 0.51 | 1 | [BackTop](naive-ui-backtop.md) |
| 0.51 | 1 | [MotionWrapper](naive-ui-motionwrapper.md) |
| 0.51 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.51 | 1 | [Badge](naive-ui-badge.md) |
| 0.51 | 1 | [FadeInExpandTransition](naive-ui-fadeinexpandtransition.md) |
| 0.52 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.52 | 1 | [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) |
| 0.52 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.52 | 1 | [CollapseTransition](naive-ui-collapsetransition.md) |
| 0.52 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.52 | 1 | [SliderTooltip](../ant-design-ant-design/antd-slidertooltip.md) |
| 0.52 | 1 | [CascaderSelectMenu](naive-ui-cascaderselectmenu.md) |
| 0.52 | 1 | [TransferList](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.53 | 1 | [ColorInputUnit](naive-ui-colorinputunit.md) |
| 0.53 | 1 | [Progress](naive-ui-progress.md) |
| 0.53 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.53 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |
| 0.53 | 2 | [Scrollbar](naive-ui-scrollbar.md), [XScrollbar](naive-ui-xscrollbar.md) |
| 0.53 | 1 | [TreeNodeCheckbox](naive-ui-treenodecheckbox.md) |
| 0.53 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.53 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.53 | 1 | [Spin](naive-ui-spin.md) |
| 0.53 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.53 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.53 | 1 | [Grid](naive-ui-grid.md) |
| 0.53 | 1 | [Equation](naive-ui-equation.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/drawer/src/Drawer.tsx`
- Read on 2026-12-02
- Fingerprint `38797c23b960`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
