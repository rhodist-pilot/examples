---
component: wobsoriano/svelte-sonner#dist/Toaster.svelte:Toaster
name: Toaster
repository: wobsoriano/svelte-sonner
origin: installed
owner: sorianorobertc@gmail.com
ownerSource: manifest
version: 1.2.3
score: 52.92
dimensions:
  accessibility: 1
  api-design: 0.1026
  code-quality: 0.9085
  composition: 0.375
  dependencies: 1
  documentation: 0.4375
  i18n: 0
  performance: 0.8384
  resilience: 0.353
  security: 1
  testing: 0
  token-compliance: 0.4026
  versioning: null
findings: 25
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-hardcoded-values
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - pluralization
  - rtl-layout-awareness
  - shadow-tokens
  - small-styles
  - spacing-tokens
  - ssr-compatibility
  - test-existence
  - text-overflow-handling
  - token-resolution-safety
  - typed-inputs
  - typography-tokens
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer-force-mount.svelte:PopperLayerForceMount
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/floating-layer/components/floating-layer-content.svelte:FloatingLayerContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer-inner.svelte:PopperLayerInner
  - sveltejs/kit#tests/src/tests/slider/slider-test-with-labels.svelte:SliderTestWithLabels
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer.svelte:PopperLayer
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9bde27b95fe5
---

# Toaster

[← all components](../../README.md) · 52.9 · svelte · wobsoriano/svelte-sonner

**Author:** <sorianorobertc@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Toaster
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toaster"]{1.000, 0.403, 0.103, 0.438, 0.000, 0.838, 0.908, 1.000, 0.000, 0.353, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.12 | 60% | 3 of 8 | 40%, below threshold |
| API Design | 0.10 | 70% | 0 of 5 | 10%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 2 could not be checked | 84% |
| Code Quality | 0.08 | 70% | 6 of 7 | 91% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 3 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 35%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Hardcoded values | Design Token Compliance | 0% | The component's styles carry few values that a token change cannot reach. | Reduce the total hardcoded style values (28 found). Each one is a value that cannot respond to a token change. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 34 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, invert, position, hotkey, expand, closeButton, offset, mobileOffset, theme, richColors, duration, visibleToasts, toastOptions, dir, gap, swipeDirections, pauseWhenPageIsHidden, loadingIcon, successIcon, errorIcon, warningIcon, closeIcon, infoIcon, containerAriaLabel, class, closeButtonAriaLabel, onblur, onfocus, onmouseenter, onmousemove, onmouseleave, ondragend, onpointerdown, onpointerup. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: onblur (event), onfocus (event), onmouseenter (event), onmousemove (event), onmouseleave (event), ondragend (event), onpointerdown (event), onpointerup (event). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 31 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Shadow tokens | Design Token Compliance | 0% | Every shadow value that a design token could carry comes from one. | Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, invert, position, hotkey, expand, closeButton, offset, mobileOffset, theme, richColors, duration, visibleToasts, toastOptions, dir, gap, swipeDirections, pauseWhenPageIsHidden, loadingIcon, successIcon, errorIcon, warningIcon, closeIcon, infoIcon, containerAriaLabel, class, closeButtonAriaLabel, onblur, onfocus, onmouseenter, onmousemove, onmouseleave, ondragend, onpointerdown, onpointerup. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Token resolution safety | Design Token Compliance | 2% | Every token the component references renders something sensible if the token is missing. | 116 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Style footprint | Performance | 35% | The component's styles stay within the budget. | Styles weigh 18785 bytes against a 8192 byte budget. Remove unused styles, consolidate duplicates, and use token references instead of repeated literals. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Spacing tokens | Design Token Compliance | 50% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Input defaults | API Design | 62% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section      aria-label="(dynamic)"  ·  aria-live="polite"  ·  aria-relevant="additions text"  ·  aria-atomic="false"
└─ ol        when filteredToasts has items  ·  onblur onfocus
   └─ Toast  when filteredToasts.filter(…) is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Toast](svelte-sonner-toast.md) | `./Toast.svelte` | 59.8 |

## How it compares

```mermaid
quadrantChart
    title Toaster
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Toaster: [0.93, 0.50] radius: 8, color: #1a7f37
    PopperLayerForceMount: [0.82, 0.58]
    FloatingLayerContent: [0.43, 0.72]
    PopperLayerInner: [0.28, 0.60]
    SliderTestWithLabels: [0.24, 0.90]
    PopperLayer: [0.23, 0.63]
    AlertDialogContent: [0.16, 0.77]
    DialogContent: [0.14, 0.77]
    PreviewCardPositioner: [0.08, 0.81]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.55 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.56 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.56 | 1 | [PopperLayerInner](../huntabyte-bits-ui/bits-ui-popperlayerinner.md) |
| 0.56 | 1 | [SliderTestWithLabels](../sveltejs-kit/tests-slidertestwithlabels.md) |
| 0.56 | 1 | [PopperLayer](../huntabyte-bits-ui/bits-ui-popperlayer.md) |
| 0.57 | 1 | [AlertDialogContent](../huntabyte-bits-ui/bits-ui-alertdialogcontent.md) |
| 0.57 | 1 | [DialogContent](../huntabyte-bits-ui/bits-ui-dialogcontent.md) |
| 0.57 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.57 | 1 | [ToastViewport](../radix-ui-primitives/radix-ui-react-toast-toastviewport.md) |
| 0.57 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.57 | 1 | [NavigationMenuContentImpl](../huntabyte-bits-ui/bits-ui-navigationmenucontentimpl.md) |
| 0.57 | 1 | [WaCodeHighlighter](../shoelace-style-webawesome/awesome-me-webawesome-wacodehighlighter.md) |
| 0.57 | 1 | [TooltipContent](../huntabyte-bits-ui/bits-ui-tooltipcontent.md) |
| 0.57 | 3 | [ContextMenuContent](../huntabyte-bits-ui/bits-ui-contextmenucontent.md), [LinkPreviewContent](../huntabyte-bits-ui/bits-ui-linkpreviewcontent.md), [MenuSubContent](../huntabyte-bits-ui/bits-ui-menusubcontent.md) |
| 0.57 | 1 | [MenuSubContentStatic](../huntabyte-bits-ui/bits-ui-menusubcontentstatic.md) |
| 0.57 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.57 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.57 | 2 | [AccordionMultiTest](../sveltejs-kit/tests-accordionmultitest.md), [AccordionSingleTest](../sveltejs-kit/tests-accordionsingletest.md) |
| 0.57 | 1 | [PopoverContent](../huntabyte-bits-ui/bits-ui-popovercontent.md) |
| 0.57 | 1 | [SliderTestMulti](../sveltejs-kit/tests-slidertestmulti.md) |
| 0.57 | 3 | [ContextMenuContentStatic](../huntabyte-bits-ui/bits-ui-contextmenucontentstatic.md), [DropdownMenuContent](../huntabyte-bits-ui/bits-ui-dropdownmenucontent.md), [PopoverContentStatic](../huntabyte-bits-ui/bits-ui-popovercontentstatic.md) |
| 0.57 | 1 | [AccordionSingleForceMountTest](../sveltejs-kit/tests-accordionsingleforcemounttest.md) |
| 0.58 | 1 | [DropShadowView](../leboncoin-spark-ios/sparkdemo-dropshadowview.md) |
| 0.58 | 1 | [SelectViewportTest](../sveltejs-kit/tests-selectviewporttest.md) |
| 0.58 | 1 | [PageHeader](../huntabyte-bits-ui/docs-pageheader.md) |
| 0.58 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.58 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.58 | 4 | [DropdownMenuContentStatic](../huntabyte-bits-ui/bits-ui-dropdownmenucontentstatic.md), [MenuContent](../huntabyte-bits-ui/bits-ui-menucontent.md), [MenuContentStatic](../huntabyte-bits-ui/bits-ui-menucontentstatic.md), [SelectContent](../huntabyte-bits-ui/bits-ui-selectcontent.md) |
| 0.58 | 1 | [Conversations](../ant-design-x/ant-design-x-conversations.md) |
| 0.58 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.58 | 2 | [MenubarContent](../huntabyte-bits-ui/bits-ui-menubarcontent.md), [MenubarContentStatic](../huntabyte-bits-ui/bits-ui-menubarcontentstatic.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/Toaster.svelte`
- Read on 2026-12-02
- Fingerprint `9bde27b95fe5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
