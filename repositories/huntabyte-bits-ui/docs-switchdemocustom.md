---
component: huntabyte/bits-ui#docs/src/lib/components/demos/switch-demo-custom.svelte:SwitchDemoCustom
name: SwitchDemoCustom
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 58.23
dimensions:
  accessibility: null
  api-design: 0.4167
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-documentation
  - state-coverage
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/checkbox-demo-custom.svelte:CheckboxDemoCustom
  - huntabyte/bits-ui#docs/src/lib/components/homepage/home-switch.svelte:HomeSwitch
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-custom.svelte:AccordionDemoCustom
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-custom.svelte:TooltipDemoCustom
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu-viewport.svelte:NavigationMenuViewport
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 76432a751d46
---

# SwitchDemoCustom

[← all components](../../README.md) · 58.2 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SwitchDemoCustom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SwitchDemoCustom"]{1.000, 0.417, 0.000, 0.000, 1.000, 1.000, 1.000, 0.000, 0.500, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 42%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, checked, ref, labelText. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, checked, ref, labelText. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

5 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
DemoContainer
└─ div
   ├─ Switch.Root
   │  └─ Switch.Thumb
   └─ Label.Root       text from computed
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [DemoContainer](docs-democontainer.md) | `../demo-container.svelte` | 64.0 |
| Label.Root | `bits-ui` | _not audited_ |
| Switch.Root | `bits-ui` | _not audited_ |
| Switch.Thumb | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SwitchDemoCustom
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SwitchDemoCustom: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxDemoCustom: [0.82, 0.45]
    HomeSwitch: [0.34, 0.90]
    AccordionDemoCustom: [0.18, 0.45]
    TooltipDemoCustom: [0.15, 0.36]
    NavigationMenuViewport +1 tied: [0.10, 0.70]
    PreviewSwitch: [0.09, 0.45]
    DatePickerContent +2 tied: [0.08, 0.67]
    ScrollAreaCorner: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [CheckboxDemoCustom](docs-checkboxdemocustom.md) |
| 0.13 | 1 | [HomeSwitch](docs-homeswitch.md) |
| 0.17 | 1 | [AccordionDemoCustom](docs-accordiondemocustom.md) |
| 0.18 | 1 | [TooltipDemoCustom](docs-tooltipdemocustom.md) |
| 0.19 | 2 | [NavigationMenuViewport](bits-ui-navigationmenuviewport.md), [ScrollAreaThumb](bits-ui-scrollareathumb.md) |
| 0.19 | 1 | [PreviewSwitch](docs-previewswitch.md) |
| 0.19 | 3 | [DatePickerContent](bits-ui-datepickercontent.md), [DatePickerContentStatic](bits-ui-datepickercontentstatic.md), [FloatingLayerArrow](bits-ui-floatinglayerarrow.md) |
| 0.19 | 1 | [ScrollAreaCorner](bits-ui-scrollareacorner.md) |
| 0.19 | 1 | [SelectHiddenInput](bits-ui-selecthiddeninput.md) |
| 0.19 | 3 | [MenuArrow](bits-ui-menuarrow.md), [PopoverArrow](bits-ui-popoverarrow.md), [TooltipArrow](bits-ui-tooltiparrow.md) |
| 0.20 | 2 | [MenubarContent](bits-ui-menubarcontent.md), [MenubarContentStatic](bits-ui-menubarcontentstatic.md) |
| 0.21 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |
| 0.21 | 1 | [NavigationMenuContent](bits-ui-navigationmenucontent.md) |
| 0.21 | 2 | [MenuCheckboxGroup](bits-ui-menucheckboxgroup.md), [MenuRadioGroup](bits-ui-menuradiogroup.md) |
| 0.21 | 1 | [NavigationMenuIndicator](bits-ui-navigationmenuindicator.md) |
| 0.21 | 1 | [ContextMenuTrigger](bits-ui-contextmenutrigger.md) |
| 0.21 | 1 | [DateFieldDemoCustom](docs-datefielddemocustom.md) |
| 0.22 | 1 | [Avatar](bits-ui-avatar.md) |
| 0.22 | 1 | [SelectDemoCustom](docs-selectdemocustom.md) |
| 0.22 | 1 | [NavigationMenuSub](bits-ui-navigationmenusub.md) |
| 0.22 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.22 | 1 | [AvatarDemo](docs-avatardemo.md) |
| 0.22 | 1 | [ToolbarGroup](bits-ui-toolbargroup.md) |
| 0.22 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.22 | 1 | [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) |
| 0.22 | 1 | [Menubar](bits-ui-menubar.md) |
| 0.22 | 1 | [MenuSubTrigger](bits-ui-menusubtrigger.md) |
| 0.22 | 1 | [LightSwitch](docs-lightswitch.md) |
| 0.22 | 1 | [Collapsible](bits-ui-collapsible.md) |
| 0.22 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.22 | 1 | [ScrollAreaScrollbar](bits-ui-scrollareascrollbar.md) |
| 0.23 | 1 | [Combobox](docs-combobox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/switch-demo-custom.svelte`
- Read on 2026-12-02
- Fingerprint `76432a751d46`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
