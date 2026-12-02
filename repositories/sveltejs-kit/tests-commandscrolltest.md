---
component: sveltejs/kit#tests/src/tests/command/command-scroll-test.svelte:CommandScrollTest
name: CommandScrollTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 63.25
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/command/command-grid-test.svelte:CommandGridTest
  - sveltejs/kit#tests/src/tests/command/command-test.svelte:CommandTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/command-demo.svelte:CommandDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/command-demo-dialog.svelte:CommandDemoDialog
  - sveltejs/kit#tests/src/tests/accordion/accordion-nested-test.svelte:AccordionNestedTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: dd3f0b814ded
---

# CommandScrollTest

[← all components](../../README.md) · 63.3 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CommandScrollTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CommandScrollTest"]{1.000, 0.200, 0.000, 0.740, 1.000, 1.000, 1.000, 0.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: separatorProps. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 12 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: separatorProps. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

21 elements, nested 6 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Command.Root
├─ Command.Input
└─ Command.List
   └─ Command.Viewport
      ├─ Command.Empty            "No results found."
      ├─ Command.Group
      │  ├─ Command.GroupHeading  "Suggestions"
      │  └─ Command.GroupItems
      │     ├─ Command.Item       "Introduction"
      │     ├─ Command.Item       "Delegation"
      │     └─ Command.Item       "Styling"
      ├─ Command.Separator
      └─ Command.Group
         ├─ Command.GroupHeading  "Components"
         └─ Command.GroupItems
            ├─ Command.Item       "Calendar"
            ├─ Command.Item       "Radio Group"
            ├─ Command.Item       "Combobox"
            ├─ Command.Item       "Select"
            ├─ Command.Item       "Dialog"
            └─ Command.Item       "Popover"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Command.Empty** — Text written directly into the component, not through translation.
- (i) **Command.GroupHeading** — Text written directly into the component, not through translation.
- (i) **Command.Item** — Text written directly into the component, not through translation.
- (i) **Command.Item** — Text written directly into the component, not through translation.
- (i) **Command.Item** — Text written directly into the component, not through translation.
- (i) **Command.GroupHeading** — Text written directly into the component, not through translation.
- (i) **Command.Item** — Text written directly into the component, not through translation.
- (i) **Command.Item** — Text written directly into the component, not through translation.
- (i) **Command.Item** — Text written directly into the component, not through translation.
- (i) **Command.Item** — Text written directly into the component, not through translation.
- (i) **Command.Item** — Text written directly into the component, not through translation.
- (i) **Command.Item** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Command.Empty | `bits-ui` | _not audited_ |
| Command.Group | `bits-ui` | _not audited_ |
| Command.GroupHeading | `bits-ui` | _not audited_ |
| Command.GroupItems | `bits-ui` | _not audited_ |
| Command.Input | `bits-ui` | _not audited_ |
| Command.Item | `bits-ui` | _not audited_ |
| Command.List | `bits-ui` | _not audited_ |
| Command.Root | `bits-ui` | _not audited_ |
| Command.Separator | `bits-ui` | _not audited_ |
| Command.Viewport | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CommandScrollTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CommandScrollTest: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandGridTest +1 tied: [0.82, 0.50]
    CommandDemo: [0.38, 0.12]
    CommandDemoDialog: [0.38, 0.12]
    AccordionNestedTest: [0.15, 0.90]
    TabsNestedTest: [0.11, 0.86]
    ContextMenuNestedSubmenuTest: [0.09, 0.90]
    ContextMenuTooltipTest: [0.09, 0.90]
    AccordionTestIsolated: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 2 | [CommandGridTest](tests-commandgridtest.md), [CommandTest](tests-commandtest.md) |
| 0.12 | 1 | [CommandDemo](../huntabyte-bits-ui/docs-commanddemo.md) |
| 0.12 | 1 | [CommandDemoDialog](../huntabyte-bits-ui/docs-commanddemodialog.md) |
| 0.17 | 1 | [AccordionNestedTest](tests-accordionnestedtest.md) |
| 0.18 | 1 | [TabsNestedTest](tests-tabsnestedtest.md) |
| 0.18 | 1 | [ContextMenuNestedSubmenuTest](tests-contextmenunestedsubmenutest.md) |
| 0.18 | 1 | [ContextMenuTooltipTest](tests-contextmenutooltiptest.md) |
| 0.18 | 1 | [AccordionTestIsolated](tests-accordiontestisolated.md) |
| 0.19 | 1 | [MenubarMenuTest](tests-menubarmenutest.md) |
| 0.19 | 1 | [MenubarNestedTest](tests-menubarnestedtest.md) |
| 0.19 | 1 | [DialogBodyPointerTest](tests-dialogbodypointertest.md) |
| 0.19 | 1 | [DropdownMenuShadowTest](tests-dropdownmenushadowtest.md) |
| 0.21 | 1 | [AlertDialogDemo](../huntabyte-bits-ui/docs-alertdialogdemo.md) |
| 0.21 | 4 | [PopoverMultipleTriggersTest](tests-popovermultipletriggerstest.md), [RadioGroupNestedTest](tests-radiogroupnestedtest.md), [ToggleGroupNestedTest](tests-togglegroupnestedtest.md), [ToolbarNestedTest](tests-toolbarnestedtest.md) |
| 0.21 | 1 | [PopoverSiblingsTest](tests-popoversiblingstest.md) |
| 0.21 | 1 | [TooltipPopoverTest](tests-tooltippopovertest.md) |
| 0.21 | 1 | [SsrIdsTest](../huntabyte-bits-ui/bits-ui-ssridstest.md) |
| 0.22 | 1 | [DropdownMenuInitiallyOpenTest](tests-dropdownmenuinitiallyopentest.md) |
| 0.22 | 1 | [ContextMenuNestedTest](tests-contextmenunestedtest.md) |
| 0.22 | 1 | [SelectViewportTest](tests-selectviewporttest.md) |
| 0.22 | 1 | [TooltipDemoCustom](../huntabyte-bits-ui/docs-tooltipdemocustom.md) |
| 0.23 | 1 | [CommandGridDemo](../huntabyte-bits-ui/docs-commandgriddemo.md) |
| 0.23 | 2 | [AccordionMultiTest](tests-accordionmultitest.md), [AccordionSingleTest](tests-accordionsingletest.md) |
| 0.23 | 1 | [HomeToolbar](../huntabyte-bits-ui/docs-hometoolbar.md) |
| 0.23 | 1 | [RangeCalendarSpreadPropsTest](tests-rangecalendarspreadpropstest.md) |
| 0.23 | 1 | [SubCommand](../huntabyte-bits-ui/docs-subcommand.md) |
| 0.24 | 3 | [RadioGroupDemo](../huntabyte-bits-ui/docs-radiogroupdemo.md), [RadioGroupDemoDisabled](../huntabyte-bits-ui/docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](../huntabyte-bits-ui/docs-radiogroupdemoreadonly.md) |
| 0.24 | 1 | [TooltipDemoTransition](../huntabyte-bits-ui/docs-tooltipdemotransition.md) |
| 0.24 | 2 | [DialogOpenOnMountTest](tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.24 | 1 | [LinkPreviewDemoTransition](../huntabyte-bits-ui/docs-linkpreviewdemotransition.md) |
| 0.24 | 1 | [ToggleGroupDemo](../huntabyte-bits-ui/docs-togglegroupdemo.md) |
| 0.24 | 1 | [NzGraphMinimap](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphminimap.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/command/command-scroll-test.svelte`
- Read on 2026-12-02
- Fingerprint `dd3f0b814ded`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
