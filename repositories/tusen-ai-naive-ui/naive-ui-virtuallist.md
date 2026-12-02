---
component: tusen-ai/naive-ui#src/virtual-list/src/VirtualList.tsx:VirtualList
name: VirtualList
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 65.23
dimensions:
  accessibility: null
  api-design: 0.675
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.7308
  resilience: 0.8
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 12
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/_internal/scrollbar/src/Scrollbar.tsx:Scrollbar
  - tusen-ai/naive-ui#src/_internal/scrollbar/src/Scrollbar.tsx:XScrollbar
  - tusen-ai/naive-ui#src/scrollbar/src/Scrollbar.tsx:NScrollbar
  - tusen-ai/naive-ui#src/notification/src/NotificationProvider.tsx:NotificationProvider
  - tusen-ai/naive-ui#src/popover/src/PopoverBody.tsx:PopoverBody
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c3221f711b3a
---

# VirtualList

[← all components](../../README.md) · 65.2 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title VirtualList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["VirtualList"]{1.000, 0.675, 0.143, 0.000, 0.731, 1.000, 1.000, 0.800, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 68%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 73% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 80% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: scrollbarProps, items, itemSize, itemResizable, itemsStyle, visibleItemsTag, visibleItemsProps, ignoreItemResize, onScroll, onWheel, onResize, defaultScrollKey, defaultScrollIndex, keyField, paddingTop, paddingBottom. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 38% | Every input declares its type. | Add types to every public input. Untyped: scrollbarProps, items, itemsStyle, visibleItemsTag, onScroll, onWheel, onResize, defaultScrollKey, paddingTop, paddingBottom. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NxScrollbar
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NxScrollbar | `../../_internal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ResponseGrid](../react-component-table/rc-component-table-responsegrid.md) | 53.3 |
| [NodeList](../react-component-tree/rc-component-tree-nodelist.md) | 60.7 |
| [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) | 67.7 |

## How it compares

```mermaid
quadrantChart
    title VirtualList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    VirtualList: [0.93, 0.50] radius: 8, color: #1a7f37
    Scrollbar +1 tied: [0.82, 0.10]
    NScrollbar: [0.79, 0.42]
    NotificationProvider: [0.78, 0.44]
    PopoverBody: [0.25, 0.20]
    Carousel: [0.17, 0.24]
    NzSiderTrigger: [0.14, 0.85]
    ImageGroup: [0.12, 0.36]
    Skeleton: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 2 | [Scrollbar](naive-ui-scrollbar.md), [XScrollbar](naive-ui-xscrollbar.md) |
| 0.32 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.32 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.35 | 1 | [PopoverBody](naive-ui-popoverbody.md) |
| 0.35 | 1 | [Carousel](naive-ui-carousel.md) |
| 0.35 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.35 | 1 | [ImageGroup](naive-ui-imagegroup.md) |
| 0.35 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.35 | 1 | [Time](naive-ui-time.md) |
| 0.36 | 1 | [DynamicTags](naive-ui-dynamictags.md) |
| 0.36 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.36 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.36 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.37 | 1 | [ColorInputUnit](naive-ui-colorinputunit.md) |
| 0.37 | 1 | [Badge](naive-ui-badge.md) |
| 0.37 | 1 | [TransferList](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.37 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.37 | 1 | [Body](naive-ui-body.md) |
| 0.37 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.37 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.37 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.37 | 1 | [MotionWrapper](naive-ui-motionwrapper.md) |
| 0.37 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.37 | 1 | [Equation](naive-ui-equation.md) |
| 0.37 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.37 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.37 | 1 | [UploadProgress](naive-ui-uploadprogress.md) |
| 0.37 | 1 | [NzTreeDropIndicator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreedropindicator.md) |
| 0.38 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.38 | 1 | [CheckboxGroup](naive-ui-checkboxgroup.md) |
| 0.38 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.38 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.38 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |
| 0.38 | 1 | [Affix](naive-ui-affix.md) |
| 0.38 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.38 | 1 | [ImagePreview](naive-ui-imagepreview.md) |
| 0.38 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.38 | 1 | [Countdown](naive-ui-countdown.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/virtual-list/src/VirtualList.tsx`
- Read on 2026-12-02
- Fingerprint `c3221f711b3a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
