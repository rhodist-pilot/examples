---
component: huntabyte/bits-ui#docs/src/lib/components/demos/dialog-demo-custom.svelte:DialogDemoCustom
name: DialogDemoCustom
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 54.17
dimensions:
  accessibility: null
  api-design: 0.2333
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.1667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-group.svelte:TooltipDemoGroup
  - huntabyte/bits-ui#docs/src/lib/components/demos/scroll-area-demo-custom.svelte:ScrollAreaDemoCustom
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/visually-hidden/visually-hidden.svelte:VisuallyHidden
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/context-menu/components/context-menu-trigger.svelte:ContextMenuTrigger
  - huntabyte/bits-ui#docs/src/lib/components/callout.svelte:Callout
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: b73613f34424
---

# DialogDemoCustom

[← all components](../../README.md) · 54.2 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DialogDemoCustom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DialogDemoCustom"]{1.000, 0.233, 0.000, 0.000, 1.000, 0.917, 1.000, 0.000, 0.167, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 23%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 17%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open, children, buttonText, contentProps, title, description. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: open, children, buttonText, contentProps, title, description. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 17% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 17% | Every optional input can be left out without breaking the component. | Add defensive access for the 5 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What it renders

15 elements, nested 6 deep: 0 interactive, 0 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
Dialog.Root
├─ Dialog.Trigger            text from computed
└─ Dialog.Portal
   ├─ Dialog.Overlay
   └─ Dialog.Content
      ├─ Dialog.Title
      │  └─ slot             slot: title
      ├─ Dialog.Description
      │  └─ slot             slot: description
      ├─ div
      │  └─ slot             slot: default
      └─ Dialog.Close
         └─ div
            ├─ X
            └─ span          name "Close"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Dialog.Close](../leboncoin-spark-web/spark-ui-components-dialog-close.md) | `bits-ui` | 81.1 |
| [Dialog.Content](../leboncoin-spark-web/spark-ui-components-dialog-content.md) | `bits-ui` | 82.3 |
| [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md) | `bits-ui` | 73.3 |
| [Dialog.Overlay](../leboncoin-spark-web/spark-ui-components-dialog-overlay.md) | `bits-ui` | 74.6 |
| [Dialog.Portal](../leboncoin-spark-web/spark-ui-components-dialog-portal.md) | `bits-ui` | 67.6 |
| Dialog.Root | `bits-ui` | _not audited_ |
| [Dialog.Title](../leboncoin-spark-web/spark-ui-components-dialog-title.md) | `bits-ui` | 74.6 |
| [Dialog.Trigger](../leboncoin-spark-web/spark-ui-components-dialog-trigger.md) | `bits-ui` | 81.1 |
| [X](../haruaki07-phosphor-svelte/x/phosphor-svelte-x.md) | `phosphor-svelte/lib/X` | 57.5 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title DialogDemoCustom
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DialogDemoCustom: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipDemoGroup: [0.82, 0.70]
    ScrollAreaDemoCustom: [0.30, 0.69]
    VisuallyHidden: [0.29, 0.61]
    ContextMenuTrigger: [0.23, 0.84]
    Callout: [0.18, 0.53]
    MenuSubTrigger: [0.13, 0.90]
    Combobox: [0.09, 0.44]
    MenuCheckboxGroup +1 tied: [0.08, 0.87]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [TooltipDemoGroup](docs-tooltipdemogroup.md) |
| 0.25 | 1 | [ScrollAreaDemoCustom](docs-scrollareademocustom.md) |
| 0.25 | 1 | [VisuallyHidden](bits-ui-visuallyhidden.md) |
| 0.26 | 1 | [ContextMenuTrigger](bits-ui-contextmenutrigger.md) |
| 0.26 | 1 | [Callout](docs-callout.md) |
| 0.26 | 1 | [MenuSubTrigger](bits-ui-menusubtrigger.md) |
| 0.26 | 1 | [Combobox](docs-combobox.md) |
| 0.26 | 2 | [MenuCheckboxGroup](bits-ui-menucheckboxgroup.md), [MenuRadioGroup](bits-ui-menuradiogroup.md) |
| 0.26 | 1 | [Avatar](bits-ui-avatar.md) |
| 0.26 | 1 | [ToolbarGroup](bits-ui-toolbargroup.md) |
| 0.26 | 1 | [NavigationMenuSub](bits-ui-navigationmenusub.md) |
| 0.26 | 1 | [AccordionDemoCustomItem](docs-accordiondemocustomitem.md) |
| 0.26 | 1 | [Menubar](bits-ui-menubar.md) |
| 0.27 | 1 | [ScrollAreaScrollbarShared](bits-ui-scrollareascrollbarshared.md) |
| 0.27 | 1 | [CheckboxGroup](bits-ui-checkboxgroup.md) |
| 0.27 | 1 | [Collapsible](bits-ui-collapsible.md) |
| 0.27 | 1 | [Accordion](bits-ui-accordion.md) |
| 0.27 | 2 | [SliderThumbLabel](bits-ui-sliderthumblabel.md), [SliderTickLabel](bits-ui-sliderticklabel.md) |
| 0.28 | 1 | [SliderThumb](bits-ui-sliderthumb.md) |
| 0.28 | 4 | [DateFieldSegment](bits-ui-datefieldsegment.md), [Label](bits-ui-label.md), [SliderTick](bits-ui-slidertick.md), [TimeFieldSegment](bits-ui-timefieldsegment.md) |
| 0.28 | 6 | [AvatarFallback](bits-ui-avatarfallback.md), [CheckboxGroupLabel](bits-ui-checkboxgrouplabel.md), [DateRangeFieldLabel](bits-ui-daterangefieldlabel.md), [SliderRange](bits-ui-sliderrange.md), [SwitchThumb](bits-ui-switchthumb.md), [TimeRangeFieldLabel](bits-ui-timerangefieldlabel.md) |
| 0.28 | 1 | [Arrow](bits-ui-arrow.md) |
| 0.28 | 1 | [ToggleGroup](bits-ui-togglegroup.md) |
| 0.28 | 1 | [Tabs](bits-ui-tabs.md) |
| 0.28 | 1 | [CheckboxDemoGroup](docs-checkboxdemogroup.md) |
| 0.29 | 1 | [ScrollArea](docs-scrollarea.md) |
| 0.29 | 1 | [AccordionDemoCheckoutSteps](docs-accordiondemocheckoutsteps.md) |
| 0.29 | 1 | [Pagination](bits-ui-pagination.md) |
| 0.29 | 1 | [AspectRatio](bits-ui-aspectratio.md) |
| 0.29 | 1 | [RatingGroupItem](bits-ui-ratinggroupitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/dialog-demo-custom.svelte`
- Read on 2026-12-04
- Fingerprint `b73613f34424`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
