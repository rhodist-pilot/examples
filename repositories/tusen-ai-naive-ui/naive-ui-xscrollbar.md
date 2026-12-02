---
component: tusen-ai/naive-ui#src/_internal/scrollbar/src/Scrollbar.tsx:XScrollbar
name: XScrollbar
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 55.17
dimensions:
  accessibility: 0.6667
  api-design: 0.6152
  code-quality: 0.7368
  composition: 0
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.746
  resilience: 0.6364
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 19
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - semantic-elements
  - semver-compliance
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/_internal/scrollbar/src/Scrollbar.tsx:Scrollbar
  - tusen-ai/naive-ui#src/space/src/Space.tsx:Space
  - tusen-ai/naive-ui#src/flex/src/Flex.tsx:Flex
  - tusen-ai/naive-ui#src/virtual-list/src/VirtualList.tsx:VirtualList
  - tusen-ai/naive-ui#src/drawer/src/DrawerBodyWrapper.tsx:DrawerBodyWrapper
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b1a646a98177
---

# XScrollbar

[← all components](../../README.md) · 55.2 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title XScrollbar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["XScrollbar"]{0.667, 1.000, 0.615, 0.000, 0.000, 0.746, 0.737, 1.000, 0.636, 0.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 · 1 could not be checked | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 62%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 75% |
| Code Quality | 0.08 | 70% | 6 of 8 | 74% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 64% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 22 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: duration, scrollable, xScrollable, trigger, useUnifiedContainer, triggerDisplayManually, container, content, containerClass, containerStyle, contentClass, contentStyle, horizontalRailStyle, verticalRailStyle, onScroll, onWheel, onResize, internalOnUpdateScrollLeft, internalHoistYRail, internalExposeWidthCssVar, yPlacement, xPlacement. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 93 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 948 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 36% | Every input declares its type. | Add types to every public input. Untyped: trigger, container, content, containerStyle, contentClass, contentStyle, horizontalRailStyle, verticalRailStyle, onScroll, onWheel, onResize, internalOnUpdateScrollLeft, yPlacement, xPlacement. |
| Input defaults | API Design | 58% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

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
component  role="none"
```

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Scrollbar](naive-ui-scrollbar.md) | identical |

## How it compares

```mermaid
quadrantChart
    title XScrollbar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    XScrollbar +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Space: [0.82, 0.83]
    Flex: [0.55, 0.90]
    VirtualList: [0.48, 0.82]
    DrawerBodyWrapper: [0.34, 0.58]
    PopoverBody: [0.33, 0.58]
    Image: [0.19, 0.66]
    Skeleton: [0.17, 0.79]
    NScrollbar: [0.08, 0.76]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Scrollbar](naive-ui-scrollbar.md) |
| 0.29 | 1 | [Space](naive-ui-space.md) |
| 0.31 | 1 | [Flex](naive-ui-flex.md) |
| 0.32 | 1 | [VirtualList](naive-ui-virtuallist.md) |
| 0.33 | 1 | [DrawerBodyWrapper](naive-ui-drawerbodywrapper.md) |
| 0.33 | 1 | [PopoverBody](naive-ui-popoverbody.md) |
| 0.34 | 1 | [Image](naive-ui-image.md) |
| 0.35 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.35 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.36 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.37 | 1 | [DrawerContent](naive-ui-drawercontent.md) |
| 0.37 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.38 | 1 | [TooltipProvider](../huntabyte-bits-ui/bits-ui-tooltipprovider.md) |
| 0.38 | 1 | [Time](naive-ui-time.md) |
| 0.38 | 1 | [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) |
| 0.38 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.38 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.38 | 1 | [AlertDialogContent](../huntabyte-bits-ui/bits-ui-alertdialogcontent.md) |
| 0.38 | 1 | [DialogContent](../huntabyte-bits-ui/bits-ui-dialogcontent.md) |
| 0.38 | 1 | [NumberAnimation](naive-ui-numberanimation.md) |
| 0.38 | 1 | [CollapseTransition](naive-ui-collapsetransition.md) |
| 0.38 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.39 | 1 | [PopperLayerInner](../huntabyte-bits-ui/bits-ui-popperlayerinner.md) |
| 0.39 | 1 | [NavigationMenuContentImpl](../huntabyte-bits-ui/bits-ui-navigationmenucontentimpl.md) |
| 0.39 | 1 | [ConfigProvider](naive-ui-configprovider.md) |
| 0.39 | 1 | [Spin](naive-ui-spin.md) |
| 0.39 | 1 | [Progress](naive-ui-progress.md) |
| 0.39 | 1 | [Grid](naive-ui-grid.md) |
| 0.39 | 1 | [Highlight](naive-ui-highlight.md) |
| 0.39 | 1 | [PopperLayer](../huntabyte-bits-ui/bits-ui-popperlayer.md) |
| 0.39 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.39 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.39 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.39 | 1 | [Badge · naive-ui](naive-ui-badge.md) |
| 0.39 | 1 | [InternalBackdrop](../mui-base-ui/base-ui-react-internalbackdrop.md) |
| 0.39 | 1 | [FocusScope](../huntabyte-bits-ui/bits-ui-focusscope.md) |
| 0.40 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.40 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.40 | 1 | [Code](naive-ui-code.md) |
| 0.40 | 1 | [Badge · spark](../leboncoin-spark-android/spark-badge.md) |

## Where these numbers came from

- Source: `src/_internal/scrollbar/src/Scrollbar.tsx`
- Read on 2026-12-02
- Fingerprint `b1a646a98177`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
