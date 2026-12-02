---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/internal/ssr-ids.test.svelte:SsrIdsTest
name: SsrIdsTest
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 65.51
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: 0
  performance: 0.6779
  resilience: null
  security: 1
  testing: 0.52
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - accessibility-tests
  - component-description
  - composed-content
  - element-access
  - few-runtime-dependencies
  - light-dependencies
  - state-coverage
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/popover/popover-siblings-test.svelte:PopoverSiblingsTest
  - sveltejs/kit#tests/src/tests/tabs/tabs-nested-test.svelte:TabsNestedTest
  - sveltejs/kit#tests/src/tests/menubar/menubar-nested-test.svelte:MenubarNestedTest
  - sveltejs/kit#tests/src/tests/accordion/accordion-nested-test.svelte:AccordionNestedTest
  - sveltejs/kit#tests/src/tests/context-menu/context-menu-nested-submenu-test.svelte:ContextMenuNestedSubmenuTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4f90813e349c
---

# SsrIdsTest

[← all components](../../README.md) · 65.5 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title SsrIdsTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["SsrIdsTest"]{1.000, 0.500, 0.100, 0.520, 0.678, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 52%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 68% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 5 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Dependency weight | Performance | 46% | The component delivers little code from outside its own repository. | The component delivers 116.3 KB of code from outside its repository, most of it from runed, tabbable, svelte-toolbelt. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

15 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NavigationMenu.Root
└─ NavigationMenu.List
   ├─ NavigationMenu.Item
   │  └─ NavigationMenu.Trigger  "Docs"
   └─ NavigationMenu.Item
      └─ NavigationMenu.Link     "Home"
ScrollArea.Root
└─ ScrollArea.Viewport           "content"
ContextMenu.Root
└─ ContextMenu.Trigger           "right click"
Combobox.Root
├─ Combobox.Input
└─ Combobox.Trigger              "open"
Calendar.Root
DateRangePicker.Root
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **NavigationMenu.Trigger** — Text written directly into the component, not through translation.
- (i) **NavigationMenu.Link** — Text written directly into the component, not through translation.
- (i) **ScrollArea.Viewport** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Trigger** — Text written directly into the component, not through translation.
- (i) **Combobox.Trigger** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Calendar.Root | `../index.js` | _not audited_ |
| [Combobox.Input](../leboncoin-spark-web/spark-ui-components-combobox-input.md) | `../index.js` | 79.9 |
| Combobox.Root | `../index.js` | _not audited_ |
| [Combobox.Trigger](../leboncoin-spark-web/spark-ui-components-combobox-trigger.md) | `../index.js` | 70.6 |
| ContextMenu.Root | `../index.js` | _not audited_ |
| ContextMenu.Trigger | `../index.js` | _not audited_ |
| DateRangePicker.Root | `../index.js` | _not audited_ |
| NavigationMenu.Item | `../index.js` | _not audited_ |
| NavigationMenu.Link | `../index.js` | _not audited_ |
| NavigationMenu.List | `../index.js` | _not audited_ |
| NavigationMenu.Root | `../index.js` | _not audited_ |
| NavigationMenu.Trigger | `../index.js` | _not audited_ |
| ScrollArea.Root | `../index.js` | _not audited_ |
| ScrollArea.Viewport | `../index.js` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SsrIdsTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SsrIdsTest: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverSiblingsTest: [0.82, 0.90]
    TabsNestedTest: [0.23, 0.80]
    MenubarNestedTest: [0.23, 0.80]
    AccordionNestedTest: [0.18, 0.85]
    ContextMenuNestedSubmenuTest: [0.16, 0.85]
    PopoverMultipleTriggersTest +3 tied: [0.16, 0.87]
    ContextMenuTooltipTest: [0.16, 0.85]
    DropdownMenuInitiallyOpenTest: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [PopoverSiblingsTest](../sveltejs-kit/tests-popoversiblingstest.md) |
| 0.12 | 1 | [TabsNestedTest](../sveltejs-kit/tests-tabsnestedtest.md) |
| 0.12 | 1 | [MenubarNestedTest](../sveltejs-kit/tests-menubarnestedtest.md) |
| 0.13 | 1 | [AccordionNestedTest](../sveltejs-kit/tests-accordionnestedtest.md) |
| 0.13 | 1 | [ContextMenuNestedSubmenuTest](../sveltejs-kit/tests-contextmenunestedsubmenutest.md) |
| 0.13 | 4 | [PopoverMultipleTriggersTest](../sveltejs-kit/tests-popovermultipletriggerstest.md), [RadioGroupNestedTest](../sveltejs-kit/tests-radiogroupnestedtest.md), [ToggleGroupNestedTest](../sveltejs-kit/tests-togglegroupnestedtest.md), [ToolbarNestedTest](../sveltejs-kit/tests-toolbarnestedtest.md) |
| 0.13 | 1 | [ContextMenuTooltipTest](../sveltejs-kit/tests-contextmenutooltiptest.md) |
| 0.15 | 1 | [DropdownMenuInitiallyOpenTest](../sveltejs-kit/tests-dropdownmenuinitiallyopentest.md) |
| 0.15 | 1 | [DropdownMenuShadowTest](../sveltejs-kit/tests-dropdownmenushadowtest.md) |
| 0.15 | 1 | [DialogBodyPointerTest](../sveltejs-kit/tests-dialogbodypointertest.md) |
| 0.15 | 1 | [Home](docs-home.md) |
| 0.16 | 1 | [TooltipPopoverTest](../sveltejs-kit/tests-tooltippopovertest.md) |
| 0.16 | 1 | [ContextMenuNestedTest](../sveltejs-kit/tests-contextmenunestedtest.md) |
| 0.16 | 1 | [BitsConfigDirectionTest](../sveltejs-kit/tests-bitsconfigdirectiontest.md) |
| 0.16 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](docs-popoverdemotransition.md) |
| 0.16 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.17 | 1 | [HomeToolbar](docs-hometoolbar.md) |
| 0.17 | 1 | [ToggleGroupDemo](docs-togglegroupdemo.md) |
| 0.17 | 1 | [TooltipDemoTransition](docs-tooltipdemotransition.md) |
| 0.17 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |
| 0.18 | 1 | [DropdownMenuDemoTransition](docs-dropdownmenudemotransition.md) |
| 0.18 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.19 | 1 | [CommandDemo](docs-commanddemo.md) |
| 0.19 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |
| 0.19 | 1 | [CommandDemoDialog](docs-commanddemodialog.md) |
| 0.19 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.19 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.19 | 1 | [ButtonDemo](docs-buttondemo.md) |
| 0.20 | 1 | [AvatarDemo](docs-avatardemo.md) |
| 0.20 | 1 | [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) |
| 0.20 | 1 | [ScrollAreaScrollbarVisible](bits-ui-scrollareascrollbarvisible.md) |
| 0.20 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.20 | 1 | [AccordionDemoMultiple](docs-accordiondemomultiple.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/internal/ssr-ids.test.svelte`
- Read on 2026-12-02
- Fingerprint `4f90813e349c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
