---
component: tusen-ai/naive-ui#src/drawer/src/DrawerBodyWrapper.tsx:DrawerBodyWrapper
name: DrawerBodyWrapper
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 56.33
dimensions:
  accessibility: 0.6667
  api-design: 0.6905
  code-quality: 0.7903
  composition: 0
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.5833
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 17
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - semver-compliance
  - simple-functions
  - ssr-compatibility
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/popover/src/PopoverBody.tsx:PopoverBody
  - tusen-ai/naive-ui#src/modal/src/BodyWrapper.tsx:BodyWrapper
  - tusen-ai/naive-ui#src/_internal/scrollbar/src/Scrollbar.tsx:Scrollbar
  - tusen-ai/naive-ui#src/_internal/scrollbar/src/Scrollbar.tsx:XScrollbar
  - tusen-ai/naive-ui#src/space/src/Space.tsx:Space
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 79cce59311ce
---

# DrawerBodyWrapper

[← all components](../../README.md) · 56.3 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title DrawerBodyWrapper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DrawerBodyWrapper"]{0.667, 1.000, 0.691, 0.143, 0.000, 0.500, 0.790, 1.000, 0.583, 0.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 · 1 could not be checked | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 69%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 79% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 58% |
| Composition & Integration | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 20 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: blockScroll, show, displayDirective, placement, contentClass, contentStyle, nativeScrollbar, scrollbarProps, trapFocus, autoFocus, showMask, maxWidth, maxHeight, minWidth, minHeight, resizable, onClickoutside, onAfterLeave, onAfterEnter, onEsc. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'displayDirective', 'placement', 'showMask', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 20% | No function in the component is too complex to follow. | The most complex function scores 26 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Typed inputs | API Design | 50% | Every input declares its type. | Add types to every public input. Untyped: show, displayDirective, placement, contentStyle, scrollbarProps, showMask, onClickoutside, onAfterLeave, onAfterEnter, onEsc. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 53% | Raw bundle is 59777 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/drawer/src/DrawerBodyWrapper.tsx:252` | `jsx-a11y/no-autofocus` | error | The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div            conditionally rendered  ·  role="none"
└─ VFocusTrap
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| VFocusTrap | `vueuc` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title DrawerBodyWrapper
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DrawerBodyWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverBody: [0.82, 0.51]
    BodyWrapper: [0.77, 0.66]
    Scrollbar +1 tied: [0.55, 0.34]
    Space: [0.45, 0.78]
    Skeleton: [0.25, 0.77]
    Flex: [0.24, 0.90]
    Image: [0.21, 0.68]
    DrawerContent: [0.08, 0.87]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [PopoverBody](naive-ui-popoverbody.md) |
| 0.31 | 1 | [BodyWrapper](naive-ui-bodywrapper.md) |
| 0.33 | 2 | [Scrollbar](naive-ui-scrollbar.md), [XScrollbar](naive-ui-xscrollbar.md) |
| 0.34 | 1 | [Space](naive-ui-space.md) |
| 0.36 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.36 | 1 | [Flex](naive-ui-flex.md) |
| 0.36 | 1 | [Image](naive-ui-image.md) |
| 0.37 | 1 | [DrawerContent](naive-ui-drawercontent.md) |
| 0.38 | 1 | [MenuOptionContent](naive-ui-menuoptioncontent.md) |
| 0.39 | 1 | [MotionWrapper](naive-ui-motionwrapper.md) |
| 0.39 | 1 | [Progress](naive-ui-progress.md) |
| 0.39 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.40 | 1 | [Grid](naive-ui-grid.md) |
| 0.40 | 1 | [FadeInExpandTransition](naive-ui-fadeinexpandtransition.md) |
| 0.40 | 1 | [TransferList](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.40 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.40 | 1 | [Time](naive-ui-time.md) |
| 0.40 | 1 | [CollapseTransition](naive-ui-collapsetransition.md) |
| 0.41 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.41 | 1 | [AvatarGroup](naive-ui-src-avatar-group-src-avatargroup-avatargroup.md) |
| 0.41 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.41 | 1 | [Spin](naive-ui-spin.md) |
| 0.41 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.41 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.41 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.41 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.41 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.41 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.41 | 1 | [MultipleCircle](naive-ui-multiplecircle.md) |
| 0.41 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.42 | 1 | [NumberAnimation](naive-ui-numberanimation.md) |
| 0.42 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.42 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.42 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.42 | 1 | [Line](naive-ui-line.md) |
| 0.42 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.42 | 1 | [UploadProgress](naive-ui-uploadprogress.md) |
| 0.42 | 1 | [Badge](naive-ui-badge.md) |
| 0.42 | 1 | [Code](naive-ui-code.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/drawer/src/DrawerBodyWrapper.tsx`
- Read on 2026-12-02
- Fingerprint `79cce59311ce`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
