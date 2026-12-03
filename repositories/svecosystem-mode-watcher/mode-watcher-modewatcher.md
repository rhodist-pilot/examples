---
component: svecosystem/mode-watcher#dist/components/mode-watcher.svelte:ModeWatcher
name: ModeWatcher
repository: svecosystem/mode-watcher
origin: installed
owner: null
ownerSource: null
version: 1.1.0
score: 64.87
dimensions:
  accessibility: null
  api-design: 0.3267
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 0.6667
  resilience: 0.8333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - style-overrides
  - test-existence
  - tree-shakability
  - typed-inputs
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/floating-layer/components/floating-layer-content.svelte:FloatingLayerContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/tooltip/components/tooltip-provider.svelte:TooltipProvider
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer-force-mount.svelte:PopperLayerForceMount
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/popover/components/popover-content.svelte:PopoverContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-sub-content-static.svelte:MenuSubContentStatic
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7c62e17fc30f
---

# ModeWatcher

[← all components](../../README.md) · 64.9 · svelte · svecosystem/mode-watcher

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ModeWatcher
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ModeWatcher"]{1.000, 0.327, 0.500, 0.000, 0.667, 1.000, 1.000, 0.833, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 33%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 83% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: track, defaultMode, themeColors, disableTransitions, darkClassNames, lightClassNames, defaultTheme, nonce, themeStorageKey, modeStorageKey, disableHeadScriptInjection, synchronousModeChanges. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: track, defaultMode, themeColors, disableTransitions, darkClassNames, lightClassNames, defaultTheme, nonce, themeStorageKey, modeStorageKey, disableHeadScriptInjection, synchronousModeChanges. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 40% | Fix the 4 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

4 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/components/mode-watcher.svelte:72` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/mode-watcher.svelte:73` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/mode-watcher.svelte:74` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/mode-watcher.svelte:75` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 1 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ModeWatcherLite  when disableHeadScriptInjection is true
ModeWatcherFull  when disableHeadScriptInjection is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ModeWatcherFull](mode-watcher-modewatcherfull.md) | `./mode-watcher-full.svelte` | 66.2 |
| [ModeWatcherLite](mode-watcher-modewatcherlite.md) | `./mode-watcher-lite.svelte` | 65.5 |

## How it compares

```mermaid
quadrantChart
    title ModeWatcher
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ModeWatcher: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatingLayerContent: [0.82, 0.32]
    TooltipProvider: [0.56, 0.43]
    PopperLayerForceMount: [0.40, 0.10]
    PopoverContent: [0.31, 0.39]
    MenuSubContentStatic: [0.24, 0.39]
    ContextMenuContent +2 tied: [0.16, 0.38]
    ContextMenuContentStatic +2 tied: [0.13, 0.39]
    TooltipContent: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.21 | 1 | [TooltipProvider](../huntabyte-bits-ui/bits-ui-tooltipprovider.md) |
| 0.21 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.22 | 1 | [PopoverContent](../huntabyte-bits-ui/bits-ui-popovercontent.md) |
| 0.22 | 1 | [MenuSubContentStatic](../huntabyte-bits-ui/bits-ui-menusubcontentstatic.md) |
| 0.22 | 3 | [ContextMenuContent](../huntabyte-bits-ui/bits-ui-contextmenucontent.md), [LinkPreviewContent](../huntabyte-bits-ui/bits-ui-linkpreviewcontent.md), [MenuSubContent](../huntabyte-bits-ui/bits-ui-menusubcontent.md) |
| 0.22 | 3 | [ContextMenuContentStatic](../huntabyte-bits-ui/bits-ui-contextmenucontentstatic.md), [DropdownMenuContent](../huntabyte-bits-ui/bits-ui-dropdownmenucontent.md), [PopoverContentStatic](../huntabyte-bits-ui/bits-ui-popovercontentstatic.md) |
| 0.22 | 1 | [TooltipContent](../huntabyte-bits-ui/bits-ui-tooltipcontent.md) |
| 0.22 | 4 | [DropdownMenuContentStatic](../huntabyte-bits-ui/bits-ui-dropdownmenucontentstatic.md), [MenuContent](../huntabyte-bits-ui/bits-ui-menucontent.md), [MenuContentStatic](../huntabyte-bits-ui/bits-ui-menucontentstatic.md), [SelectContent](../huntabyte-bits-ui/bits-ui-selectcontent.md) |
| 0.23 | 1 | [SelectContentStatic](../huntabyte-bits-ui/bits-ui-selectcontentstatic.md) |
| 0.23 | 1 | [DialogContent](../huntabyte-bits-ui/bits-ui-dialogcontent.md) |
| 0.23 | 1 | [AlertDialogContent](../huntabyte-bits-ui/bits-ui-alertdialogcontent.md) |
| 0.23 | 1 | [NavigationMenuContentImpl](../huntabyte-bits-ui/bits-ui-navigationmenucontentimpl.md) |
| 0.24 | 1 | [BitsConfig](../huntabyte-bits-ui/bits-ui-bitsconfig.md) |
| 0.24 | 1 | [FocusScope](../huntabyte-bits-ui/bits-ui-focusscope.md) |
| 0.24 | 2 | [LinkPreviewContentStatic](../huntabyte-bits-ui/bits-ui-linkpreviewcontentstatic.md), [TooltipContentStatic](../huntabyte-bits-ui/bits-ui-tooltipcontentstatic.md) |
| 0.24 | 1 | [Combobox](../huntabyte-bits-ui/bits-ui-combobox.md) |
| 0.24 | 1 | [Select](../huntabyte-bits-ui/bits-ui-select.md) |
| 0.24 | 1 | [PopperLayerInner](../huntabyte-bits-ui/bits-ui-popperlayerinner.md) |
| 0.25 | 1 | [LinkPreview](../huntabyte-bits-ui/bits-ui-linkpreview.md) |
| 0.25 | 1 | [PopperLayer](../huntabyte-bits-ui/bits-ui-popperlayer.md) |
| 0.25 | 1 | [DismissibleLayer](../huntabyte-bits-ui/bits-ui-dismissiblelayer.md) |
| 0.25 | 1 | [Menu](../huntabyte-bits-ui/bits-ui-menu.md) |
| 0.25 | 1 | [PopperContent](../huntabyte-bits-ui/bits-ui-poppercontent.md) |
| 0.25 | 2 | [MenubarContent](../huntabyte-bits-ui/bits-ui-menubarcontent.md), [MenubarContentStatic](../huntabyte-bits-ui/bits-ui-menubarcontentstatic.md) |
| 0.25 | 1 | [Example](../leboncoin-spark-android/spark-catalog-example.md) |
| 0.26 | 1 | [ConfiguratorComponentScreen](../leboncoin-spark-android/spark-catalog-configuratorcomponentscreen.md) |
| 0.26 | 4 | [IconsTabsSample](../leboncoin-spark-android/spark-catalog-iconstabssample.md), [MultiSelectDropdown](../leboncoin-spark-android/spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md), [ScrollableTabsSample](../leboncoin-spark-android/spark-catalog-scrollabletabssample.md), [TabSimpleSample](../leboncoin-spark-android/spark-catalog-tabsimplesample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/components/mode-watcher.svelte`
- Read on 2026-12-02
- Fingerprint `7c62e17fc30f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
