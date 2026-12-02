---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu-indicator.svelte:NavigationMenuIndicator
name: NavigationMenuIndicator
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 60.24
dimensions:
  accessibility: null
  api-design: 0.4
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.707
  resilience: 0.4
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - light-dependencies
  - null-tolerance
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu-content.svelte:NavigationMenuContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu-viewport.svelte:NavigationMenuViewport
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-thumb.svelte:ScrollAreaThumb
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-corner.svelte:ScrollAreaCorner
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/date-picker/components/date-picker-content.svelte:DatePickerContent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 248d0fec6b3d
---

# NavigationMenuIndicator

[← all components](../../README.md) · 60.2 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title NavigationMenuIndicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NavigationMenuIndicator"]{1.000, 0.400, 0.071, 0.000, 0.707, 0.938, 1.000, 0.400, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 40%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 71% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 40%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, children, child, forceMount. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, ref, children, child, forceMount. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 40% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 40% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 55% | The component delivers little code from outside its own repository. | The component delivers 82.0 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Portal            when indicatorState.context.indicatorTrackRef.current is true
└─ PresenceLayer
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Portal | `#lib/bits/utilities/portal/portal.svelte` | _not audited_ |
| [PresenceLayer](bits-ui-presencelayer.md) | `#lib/bits/utilities/presence-layer/presence-layer.svelte` | 58.2 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title NavigationMenuIndicator
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NavigationMenuIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuContent: [0.82, 0.50]
    NavigationMenuViewport: [0.30, 0.50]
    ScrollAreaThumb: [0.28, 0.68]
    ScrollAreaCorner: [0.26, 0.57]
    DatePickerContent +2 tied: [0.25, 0.56]
    MenuArrow +2 tied: [0.22, 0.90]
    MenubarContent +1 tied: [0.21, 0.79]
    NavigationMenuContentImpl: [0.08, 0.58]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [NavigationMenuContent](bits-ui-navigationmenucontent.md) |
| 0.12 | 1 | [NavigationMenuViewport](bits-ui-navigationmenuviewport.md) |
| 0.13 | 1 | [ScrollAreaThumb](bits-ui-scrollareathumb.md) |
| 0.13 | 1 | [ScrollAreaCorner](bits-ui-scrollareacorner.md) |
| 0.13 | 3 | [DatePickerContent](bits-ui-datepickercontent.md), [DatePickerContentStatic](bits-ui-datepickercontentstatic.md), [FloatingLayerArrow](bits-ui-floatinglayerarrow.md) |
| 0.14 | 3 | [MenuArrow](bits-ui-menuarrow.md), [PopoverArrow](bits-ui-popoverarrow.md), [TooltipArrow](bits-ui-tooltiparrow.md) |
| 0.14 | 2 | [MenubarContent](bits-ui-menubarcontent.md), [MenubarContentStatic](bits-ui-menubarcontentstatic.md) |
| 0.17 | 1 | [NavigationMenuContentImpl](bits-ui-navigationmenucontentimpl.md) |
| 0.18 | 1 | [ScrollAreaScrollbar](bits-ui-scrollareascrollbar.md) |
| 0.18 | 2 | [LinkPreviewContentStatic](bits-ui-linkpreviewcontentstatic.md), [TooltipContentStatic](bits-ui-tooltipcontentstatic.md) |
| 0.18 | 1 | [MenubarMenu](bits-ui-menubarmenu.md) |
| 0.19 | 3 | [ScrollAreaScrollbarAuto](bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](bits-ui-scrollareascrollbarscroll.md) |
| 0.19 | 1 | [PresenceLayer](bits-ui-presencelayer.md) |
| 0.19 | 1 | [SelectContentStatic](bits-ui-selectcontentstatic.md) |
| 0.19 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.19 | 1 | [FocusScope](bits-ui-focusscope.md) |
| 0.19 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.19 | 6 | [CheckboxInput](bits-ui-checkboxinput.md), [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md), [RadioGroupInput](bits-ui-radiogroupinput.md), [RatingGroupInput](bits-ui-ratinggroupinput.md), [SwitchInput](bits-ui-switchinput.md), [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md) |
| 0.19 | 2 | [ScrollAreaScrollbarX](bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](bits-ui-scrollareascrollbary.md) |
| 0.20 | 4 | [DropdownMenuContentStatic](bits-ui-dropdownmenucontentstatic.md), [MenuContent](bits-ui-menucontent.md), [MenuContentStatic](bits-ui-menucontentstatic.md), [SelectContent](bits-ui-selectcontent.md) |
| 0.20 | 1 | [EscapeLayer](bits-ui-escapelayer.md) |
| 0.20 | 1 | [AvatarImage](bits-ui-avatarimage.md) |
| 0.20 | 1 | [FloatingLayerAnchor](bits-ui-floatinglayeranchor.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu-indicator.svelte`
- Read on 2026-12-02
- Fingerprint `248d0fec6b3d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
