---
component: tusen-ai/naive-ui#src/image/src/Image.tsx:Image
name: Image
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 60.21
dimensions:
  accessibility: 0.6667
  api-design: 0.7213
  code-quality: 0.8895
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.3171
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 17
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - semantic-elements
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
  - tusen-ai/naive-ui#src/avatar/src/Avatar.tsx:Avatar
  - tusen-ai/naive-ui#src/space/src/Space.tsx:Space
  - tusen-ai/naive-ui#src/drawer/src/DrawerContent.tsx:DrawerContent
  - tusen-ai/naive-ui#src/flex/src/Flex.tsx:Flex
  - tusen-ai/naive-ui#src/_internal/scrollbar/src/Scrollbar.tsx:Scrollbar
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3a756a0aa454
---

# Image

[← all components](../../README.md) · 60.2 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Image
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Image"]{0.667, 1.000, 0.721, 0.143, 0.000, 0.317, 0.889, 1.000, 0.667, 0.625, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 · 1 could not be checked | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 72% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 32%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 89% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: alt, height, imgProps, previewedImgProps, lazy, intersectionObserverOptions, objectFit, previewSrc, fallbackSrc, width, src, previewDisabled, loadDescription, onError, onLoad. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'error' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump; slot 'placeholder' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 146328 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 30% | No function in the component is too complex to follow. | The most complex function scores 24 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Compressed bundle size | Performance | 37% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 23102 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Typed inputs | API Design | 47% | Every input declares its type. | Add types to every public input. Untyped: height, imgProps, previewedImgProps, intersectionObserverOptions, objectFit, width, onError, onLoad. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input defaults | API Design | 62% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div               role="none"
└─ NImagePreview  conditionally rendered
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NImagePreview | `./ImagePreview` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Image
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Image: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar: [0.82, 0.59]
    Space: [0.71, 0.75]
    DrawerContent: [0.52, 0.71]
    Flex: [0.38, 0.84]
    Scrollbar +1 tied: [0.28, 0.27]
    Time: [0.20, 0.90]
    PopoverBody: [0.16, 0.39]
    DrawerBodyWrapper: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Avatar](naive-ui-avatar.md) |
| 0.31 | 1 | [Space](naive-ui-space.md) |
| 0.32 | 1 | [DrawerContent](naive-ui-drawercontent.md) |
| 0.34 | 1 | [Flex](naive-ui-flex.md) |
| 0.34 | 2 | [Scrollbar](naive-ui-scrollbar.md), [XScrollbar](naive-ui-xscrollbar.md) |
| 0.35 | 1 | [Time](naive-ui-time.md) |
| 0.35 | 1 | [PopoverBody](naive-ui-popoverbody.md) |
| 0.36 | 1 | [DrawerBodyWrapper](naive-ui-drawerbodywrapper.md) |
| 0.36 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.37 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.37 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.37 | 1 | [CollapseTransition](naive-ui-collapsetransition.md) |
| 0.37 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.37 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.37 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.38 | 1 | [TooltipProvider](../huntabyte-bits-ui/bits-ui-tooltipprovider.md) |
| 0.38 | 1 | [Rect](naive-ui-rect.md) |
| 0.38 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.39 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.39 | 1 | [Highlight](naive-ui-highlight.md) |
| 0.39 | 1 | [Spin](naive-ui-spin.md) |
| 0.39 | 1 | [Popselect](naive-ui-popselect.md) |
| 0.39 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.39 | 1 | [Progress](naive-ui-progress.md) |
| 0.39 | 1 | [InternalBackdrop](../mui-base-ui/base-ui-react-internalbackdrop.md) |
| 0.39 | 1 | [ConfigProvider](naive-ui-configprovider.md) |
| 0.39 | 1 | [NIcon](naive-ui-nicon.md) |
| 0.39 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.39 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.39 | 1 | [Element](naive-ui-element.md) |
| 0.39 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.39 | 1 | [FocusScope](../huntabyte-bits-ui/bits-ui-focusscope.md) |
| 0.39 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.39 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.39 | 1 | [Ellipsis](naive-ui-ellipsis.md) |
| 0.39 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.39 | 1 | [FilterDropdownMenuWrapper](../ant-design-ant-design/antd-filterdropdownmenuwrapper.md) |
| 0.39 | 1 | [Code](naive-ui-code.md) |
| 0.40 | 1 | [LinkPreview](../huntabyte-bits-ui/bits-ui-linkpreview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/image/src/Image.tsx`
- Read on 2026-12-02
- Fingerprint `3a756a0aa454`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
