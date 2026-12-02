---
component: huntabyte/bits-ui#docs/src/lib/components/demos/link-preview-demo-transition.svelte:LinkPreviewDemoTransition
name: LinkPreviewDemoTransition
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.55
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9674
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - import-hygiene
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/context-menu-demo-transition.svelte:ContextMenuDemoTransition
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo.svelte:TooltipDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/avatar-demo.svelte:AvatarDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/select-demo-custom-anchor.svelte:SelectDemoCustomAnchor
  - huntabyte/bits-ui#docs/src/lib/components/light-switch.svelte:LightSwitch
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 37834dd377ec
---

# LinkPreviewDemoTransition

[← all components](../../README.md) · 57.5 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title LinkPreviewDemoTransition
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["LinkPreviewDemoTransition"]{1.000, 0.500, 0.000, 0.000, 0.967, 0.938, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 97% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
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
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

7 elements, nested 5 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
LinkPreview.Root
├─ LinkPreview.Trigger
│  └─ Avatar.Root
│     └─ div
│        ├─ Avatar.Image
│        └─ Avatar.Fallback  "HB"
└─ LinkPreview.Content
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Avatar.Fallback** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Avatar.Fallback | `bits-ui` | _not audited_ |
| [Avatar.Image](../leboncoin-spark-web/spark-ui-components-avatar-image.md) | `bits-ui` | 82.1 |
| Avatar.Root | `bits-ui` | _not audited_ |
| LinkPreview.Content | `bits-ui` | _not audited_ |
| LinkPreview.Root | `bits-ui` | _not audited_ |
| LinkPreview.Trigger | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title LinkPreviewDemoTransition
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    LinkPreviewDemoTransition: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuDemoTransition +1 tied: [0.82, 0.50]
    AvatarDemo: [0.52, 0.53]
    SelectDemoCustomAnchor: [0.50, 0.51]
    LightSwitch: [0.44, 0.56]
    RadioGroupDemo +2 tied: [0.32, 0.53]
    AlertDialogDemo: [0.20, 0.53]
    TooltipPopoverTest: [0.08, 0.90]
    ContextMenuNestedTest: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.06 | 1 | [AvatarDemo](docs-avatardemo.md) |
| 0.06 | 1 | [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) |
| 0.07 | 1 | [LightSwitch](docs-lightswitch.md) |
| 0.08 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.09 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.11 | 1 | [TooltipPopoverTest](../sveltejs-kit/tests-tooltippopovertest.md) |
| 0.11 | 1 | [ContextMenuNestedTest](../sveltejs-kit/tests-contextmenunestedtest.md) |
| 0.11 | 1 | [HomeToolbar](docs-hometoolbar.md) |
| 0.11 | 2 | [DropdownMenuInitiallyOpenTest](../sveltejs-kit/tests-dropdownmenuinitiallyopentest.md), [TooltipDemoTransition](docs-tooltipdemotransition.md) |
| 0.12 | 1 | [TooltipDemoCustom](docs-tooltipdemocustom.md) |
| 0.12 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](docs-popoverdemotransition.md) |
| 0.12 | 1 | [ToggleGroupDemo](docs-togglegroupdemo.md) |
| 0.12 | 1 | [DropdownMenuDemoTransition](docs-dropdownmenudemotransition.md) |
| 0.13 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.13 | 1 | [DropdownMenuShadowTest](../sveltejs-kit/tests-dropdownmenushadowtest.md) |
| 0.13 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.13 | 1 | [DialogBodyPointerTest](../sveltejs-kit/tests-dialogbodypointertest.md) |
| 0.13 | 1 | [CollapsibleDemoTransitions](docs-collapsibledemotransitions.md) |
| 0.13 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |
| 0.13 | 1 | [ContextMenuTooltipTest](../sveltejs-kit/tests-contextmenutooltiptest.md) |
| 0.13 | 1 | [MenubarNestedTest](../sveltejs-kit/tests-menubarnestedtest.md) |
| 0.13 | 1 | [ContextMenuNestedSubmenuTest](../sveltejs-kit/tests-contextmenunestedsubmenutest.md) |
| 0.13 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.13 | 1 | [TooltipDemoCustomAnchor](docs-tooltipdemocustomanchor.md) |
| 0.14 | 2 | [DateFieldDemo](docs-datefielddemo.md), [TimeFieldDemo](docs-timefielddemo.md) |
| 0.14 | 4 | [PopoverMultipleTriggersTest](../sveltejs-kit/tests-popovermultipletriggerstest.md), [RadioGroupNestedTest](../sveltejs-kit/tests-radiogroupnestedtest.md), [ToggleGroupNestedTest](../sveltejs-kit/tests-togglegroupnestedtest.md), [ToolbarNestedTest](../sveltejs-kit/tests-toolbarnestedtest.md) |
| 0.14 | 1 | [SwitchDemo](docs-switchdemo.md) |
| 0.14 | 1 | [ToggleDemo](docs-toggledemo.md) |
| 0.15 | 1 | [FileUploadComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadcomponentview.md) |
| 0.15 | 1 | [TabsNestedTest](../sveltejs-kit/tests-tabsnestedtest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/link-preview-demo-transition.svelte`
- Read on 2026-12-02
- Fingerprint `37834dd377ec`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
