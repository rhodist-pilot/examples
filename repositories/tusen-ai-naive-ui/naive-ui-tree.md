---
component: tusen-ai/naive-ui#src/tree/src/Tree.tsx:Tree
name: Tree
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 54.05
dimensions:
  accessibility: null
  api-design: 0.5148
  code-quality: 0.7368
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.2602
  resilience: 0.6428
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.2222
findings: 20
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - deprecation-hygiene
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - semver-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - ssr-compatibility
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/slider/src/Slider.tsx:Slider
  - tusen-ai/naive-ui#src/form/src/FormItem.tsx:FormItem
  - tusen-ai/naive-ui#src/transfer/src/Transfer.tsx:Transfer
  - tusen-ai/naive-ui#src/carousel/src/Carousel.tsx:Carousel
  - tusen-ai/naive-ui#src/virtual-list/src/VirtualList.tsx:VirtualList
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 81d6087db1ef
---

# Tree

[← all components](../../README.md) · 54.0 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Tree
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Tree"]{1.000, 0.515, 0.143, 0.000, 0.260, 0.737, 1.000, 0.643, 0.625, 0.222, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 51%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 26%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 74% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 64% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 1 of 3 | 22%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Deprecations | Versioning & Stability | 0% | Every deprecated input is marked as deprecated and says what to use instead. | Annotate deprecated inputs and include migration guidance naming what to use instead: leafOnly. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 56 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: accordion, showIrrelevantNodes, data, expandOnDragenter, expandOnClick, checkOnClick, cancelable, checkable, draggable, blockNode, blockLine, showLine, disabled, checkedKeys, defaultCheckedKeys, selectedKeys, defaultSelectedKeys, multiple, pattern, onLoad, cascade, selectable, scrollbarProps, allowDrop, animated, ellipsis, checkboxPlacement, virtualScroll, watchProps, renderLabel, renderPrefix, renderSuffix, nodeProps, keyboard, getChildren, onDragenter, onDragleave, onDragend, onDragstart, onDragover, onDrop, onUpdateCheckedKeys, onUpdate:checkedKeys, onUpdateSelectedKeys, onUpdate:selectedKeys, internalTreeSelect, internalScrollable, internalScrollablePadding, internalRenderEmpty, internalHighlightKeySet, internalUnifySelectCheck, internalCheckboxFocusable, internalFocusable, checkStrategy, spinProps, leafOnly. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'empty' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 191 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 181889 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1804 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Compressed bundle size | Performance | 22% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 26307 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Typed inputs | API Design | 46% | Every input declares its type. | Add types to every public input. Untyped: data, checkOnClick, checkedKeys, defaultCheckedKeys, selectedKeys, defaultSelectedKeys, onLoad, scrollbarProps, allowDrop, checkboxPlacement, watchProps, renderLabel, renderPrefix, renderSuffix, nodeProps, getChildren, onDragenter, onDragleave, onDragend, onDragstart, onDragover, onDrop, onUpdateCheckedKeys, onUpdate:checkedKeys, onUpdateSelectedKeys, onUpdate:selectedKeys, internalRenderEmpty, internalHighlightKeySet, checkStrategy, spinProps. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NxScrollbar    conditionally rendered  ·  onKeydown
NxScrollbar    conditionally rendered  ·  onKeydown
div            conditionally rendered  ·  onKeydown
└─ createNode  conditionally rendered
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **createNode** — Rhodist could not tell what kind of element \<createNode> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NxScrollbar | `../../_internal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Tree
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tree · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Slider: [0.82, 0.56]
    FormItem: [0.48, 0.63]
    Transfer · naive-ui: [0.11, 0.61]
    Carousel: [0.10, 0.63]
    VirtualList: [0.10, 0.80]
    Time: [0.09, 0.90]
    NzSliderHandle: [0.08, 0.90]
    DynamicTags: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.49 | 1 | [Slider](naive-ui-slider.md) |
| 0.51 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.53 | 1 | [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.53 | 1 | [Carousel](naive-ui-carousel.md) |
| 0.53 | 1 | [VirtualList](naive-ui-virtuallist.md) |
| 0.53 | 1 | [Time](naive-ui-time.md) |
| 0.53 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |
| 0.53 | 1 | [DynamicTags](naive-ui-dynamictags.md) |
| 0.53 | 1 | [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) |
| 0.53 | 1 | [TreeNodeContent](naive-ui-treenodecontent.md) |
| 0.53 | 1 | [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) |
| 0.53 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.54 | 1 | [PopoverBody](naive-ui-popoverbody.md) |
| 0.54 | 1 | [Badge](naive-ui-badge.md) |
| 0.54 | 1 | [Form](naive-ui-form.md) |
| 0.54 | 1 | [RadioGroup](naive-ui-radiogroup.md) |
| 0.54 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.54 | 1 | [Popconfirm](naive-ui-popconfirm.md) |
| 0.54 | 1 | [Grid](naive-ui-grid.md) |
| 0.54 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.54 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.54 | 1 | [Tree · @rc-component/tree](../react-component-tree/rc-component-tree-tree.md) |
| 0.55 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.55 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.55 | 1 | [Countdown](naive-ui-countdown.md) |
| 0.55 | 1 | [Cell](naive-ui-cell.md) |
| 0.55 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.55 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.55 | 1 | [TransferList](naive-ui-src-transfer-src-transferlist-transferlist.md) |
| 0.55 | 1 | [ColorInputUnit](naive-ui-colorinputunit.md) |
| 0.55 | 1 | [ManagerProvider](../storybookjs-storybook/storybook-managerprovider.md) |
| 0.55 | 1 | [Avatar](naive-ui-avatar.md) |
| 0.55 | 1 | [Body](naive-ui-body.md) |
| 0.55 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.55 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.55 | 1 | [NSubmenu](naive-ui-nsubmenu.md) |
| 0.55 | 1 | [Progress](naive-ui-progress.md) |
| 0.55 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.55 | 1 | [TooltipContent](../huntabyte-bits-ui/bits-ui-tooltipcontent.md) |
| 0.55 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |

## Where these numbers came from

- Source: `src/tree/src/Tree.tsx`
- Read on 2026-12-02
- Fingerprint `81d6087db1ef`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
