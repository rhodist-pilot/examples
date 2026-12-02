---
component: tusen-ai/naive-ui#src/cascader/src/CascaderSelectMenu.tsx:CascaderSelectMenu
name: CascaderSelectMenu
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 64.53
dimensions:
  accessibility: null
  api-design: 0.6805
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.1818
  resilience: 0.8333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - small-bundle
  - small-compressed-bundle
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/highlight/src/Highlight.tsx:Highlight
  - tusen-ai/naive-ui#src/descriptions/src/DescriptionsItem.ts:DescriptionsItem
  - tusen-ai/naive-ui#src/data-table/src/HeaderButton/RenderFilter.ts:RenderFilter
  - tusen-ai/naive-ui#src/_internal/select-menu/src/SelectGroupHeader.tsx:SelectGroupHeader
  - tusen-ai/naive-ui#src/_internal/select-menu/src/SelectOption.tsx:SelectOption
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5f54c24ba7b5
---

# CascaderSelectMenu

[← all components](../../README.md) · 64.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title CascaderSelectMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CascaderSelectMenu"]{1.000, 0.680, 0.143, 0.000, 0.182, 1.000, 1.000, 0.833, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 68%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 18%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 83% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, show, pattern, multiple, tmNodes, filter, labelField, separator. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 105936 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 16699 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 63% | Every input declares its type. | Add types to every public input. Untyped: value, tmNodes, filter. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CascaderSelectMenu
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CascaderSelectMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    Highlight: [0.82, 0.57]
    DescriptionsItem: [0.44, 0.53]
    RenderFilter: [0.24, 0.56]
    SelectGroupHeader +1 tied: [0.24, 0.42]
    DropdownGroupHeader: [0.19, 0.56]
    MenuMask: [0.18, 0.51]
    ChipOutlined +1 tied: [0.17, 0.90]
    NDialogProvider: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [Highlight](naive-ui-highlight.md) |
| 0.17 | 1 | [DescriptionsItem](naive-ui-descriptionsitem.md) |
| 0.19 | 1 | [RenderFilter](naive-ui-renderfilter.md) |
| 0.19 | 2 | [SelectGroupHeader](naive-ui-selectgroupheader.md), [SelectOption](naive-ui-selectoption.md) |
| 0.20 | 1 | [DropdownGroupHeader](naive-ui-dropdowngroupheader.md) |
| 0.20 | 1 | [MenuMask](naive-ui-menumask.md) |
| 0.20 | 2 | [ChipOutlined](../leboncoin-spark-android/spark-chipoutlined.md), [ChipTinted](../leboncoin-spark-android/spark-chiptinted.md) |
| 0.21 | 1 | [NDialogProvider](naive-ui-ndialogprovider.md) |
| 0.21 | 1 | [RenderSorter](naive-ui-rendersorter.md) |
| 0.21 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.22 | 1 | [PanelCol](naive-ui-panelcol.md) |
| 0.22 | 1 | [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) |
| 0.22 | 1 | [LoadingBar](naive-ui-loadingbar.md) |
| 0.23 | 1 | [Time](naive-ui-time.md) |
| 0.23 | 1 | [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) |
| 0.23 | 1 | [NumberAnimation](naive-ui-numberanimation.md) |
| 0.23 | 1 | [Equation](naive-ui-equation.md) |
| 0.23 | 1 | [ScrollLock](../huntabyte-bits-ui/bits-ui-scrolllock.md) |
| 0.23 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.24 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.24 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.24 | 1 | [WebAwesomeFormAssociatedElement](../shoelace-style-webawesome/awesome-me-webawesome-webawesomeformassociatedelement.md) |
| 0.24 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.24 | 1 | [DisclosurePanel](../tailwindlabs-headlessui/headlessui-vue-disclosurepanel.md) |
| 0.24 | 1 | [NModalProvider](naive-ui-nmodalprovider.md) |
| 0.24 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.24 | 1 | [Badge](naive-ui-badge.md) |
| 0.24 | 1 | [DraggableCore](../react-grid-layout-react-draggable/react-draggable-draggablecore.md) |
| 0.25 | 1 | [ConfigProvider](naive-ui-configprovider.md) |
| 0.25 | 1 | [BadgeIntentPreview](../leboncoin-spark-android/spark-badgeintentpreview.md) |
| 0.25 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.25 | 2 | [Button](../mui-base-ui/base-ui-react-button.md), [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) |
| 0.25 | 2 | [IconSwitchTransition](naive-ui-iconswitchtransition.md), [Wrapper](naive-ui-wrapper.md) |
| 0.25 | 1 | [ModeWatcherFull](../svecosystem-mode-watcher/mode-watcher-modewatcherfull.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/cascader/src/CascaderSelectMenu.tsx`
- Read on 2026-12-02
- Fingerprint `5f54c24ba7b5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
