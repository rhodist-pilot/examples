---
component: tusen-ai/naive-ui#src/modal/src/Modal.tsx:Modal
name: Modal
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 53.78
dimensions:
  accessibility: null
  api-design: 0.6411
  code-quality: 0.7858
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.2771
  resilience: 0.4355
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 18
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - semver-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/modal/src/BodyWrapper.tsx:BodyWrapper
  - tusen-ai/naive-ui#src/popconfirm/src/Popconfirm.tsx:Popconfirm
  - tusen-ai/naive-ui#src/drawer/src/Drawer.tsx:Drawer
  - tusen-ai/naive-ui#src/drawer/src/DrawerBodyWrapper.tsx:DrawerBodyWrapper
  - tusen-ai/naive-ui#src/skeleton/src/Skeleton.tsx:Skeleton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d44469990d9a
---

# Modal

[← all components](../../README.md) · 53.8 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Modal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Modal"]{1.000, 0.641, 0.143, 0.000, 0.277, 0.786, 1.000, 0.435, 0.375, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 64%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 28%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 79% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 44%, below threshold |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 31 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, showMask, maskClosable, preset, to, displayDirective, transformOrigin, zIndex, autoFocus, trapFocus, closeOnEsc, blockScroll, draggable, onEsc, onUpdate:show, onUpdateShow, onAfterEnter, onBeforeLeave, onAfterLeave, onClose, onPositiveClick, onNegativeClick, onMaskClick, internalDialog, internalModal, internalAppear, overlayStyle, onBeforeHide, onAfterHide, onHide, unstableShowMask. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 37 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 174504 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Compressed bundle size | Performance | 26% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 25353 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Typed inputs | API Design | 35% | Every input declares its type. | Add types to every public input. Untyped: preset, to, displayDirective, transformOrigin, draggable, onEsc, onUpdate:show, onUpdateShow, onAfterEnter, onBeforeLeave, onAfterLeave, onClose, onPositiveClick, onNegativeClick, onMaskClick, internalAppear, overlayStyle, onBeforeHide, onAfterHide, onHide. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/modal/src/Modal.tsx:360` | `jsx-a11y/no-autofocus` | error | The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users. |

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
    title Modal
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Modal: [0.93, 0.50] radius: 8, color: #1a7f37
    BodyWrapper: [0.82, 0.63]
    Popconfirm: [0.69, 0.63]
    Drawer: [0.61, 0.62]
    DrawerBodyWrapper: [0.54, 0.61]
    Skeleton: [0.41, 0.80]
    Alert: [0.37, 0.76]
    PopoverBody: [0.34, 0.62]
    FadeInExpandTransition: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.44 | 1 | [BodyWrapper](naive-ui-bodywrapper.md) |
| 0.45 | 1 | [Popconfirm](naive-ui-popconfirm.md) |
| 0.45 | 1 | [Drawer](naive-ui-drawer.md) |
| 0.46 | 1 | [DrawerBodyWrapper](naive-ui-drawerbodywrapper.md) |
| 0.47 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.47 | 1 | [Alert](naive-ui-alert.md) |
| 0.47 | 1 | [PopoverBody](naive-ui-popoverbody.md) |
| 0.49 | 1 | [FadeInExpandTransition](naive-ui-fadeinexpandtransition.md) |
| 0.50 | 1 | [CollapseTransition](naive-ui-collapsetransition.md) |
| 0.50 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.50 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.50 | 1 | [MotionWrapper](naive-ui-motionwrapper.md) |
| 0.51 | 1 | [Body](naive-ui-body.md) |
| 0.51 | 1 | [MessageEnvironment](naive-ui-messageenvironment.md) |
| 0.51 | 1 | [Time](naive-ui-time.md) |
| 0.51 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.51 | 1 | [ImageGroup](naive-ui-imagegroup.md) |
| 0.51 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.51 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.51 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.51 | 1 | [TransferList](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.51 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.51 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.52 | 1 | [PopconfirmPanel](naive-ui-popconfirmpanel.md) |
| 0.52 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |
| 0.52 | 1 | [ImagePreview](naive-ui-imagepreview.md) |
| 0.52 | 1 | [Grid](naive-ui-grid.md) |
| 0.52 | 1 | [BackTop](naive-ui-backtop.md) |
| 0.52 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.52 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.52 | 1 | [ColorPicker](naive-ui-colorpicker.md) |
| 0.52 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.52 | 1 | [Ellipsis](naive-ui-ellipsis.md) |
| 0.52 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.52 | 2 | [App · next](../vercel-next-js/next-app.md), [App · next](../vercel-next-js/next-app.md) |
| 0.52 | 1 | [NumberFieldScrubArea](../mui-base-ui/base-ui-react-numberfieldscrubarea.md) |
| 0.52 | 1 | [UploadProgress](naive-ui-uploadprogress.md) |
| 0.52 | 1 | [NzTreeNodeSwitcher](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeswitcher.md) |
| 0.52 | 1 | [TooltipProvider](../huntabyte-bits-ui/bits-ui-tooltipprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/modal/src/Modal.tsx`
- Read on 2026-12-02
- Fingerprint `d44469990d9a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
