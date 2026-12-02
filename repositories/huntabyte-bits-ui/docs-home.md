---
component: huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/home.svelte:Home
name: Home
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 56.98
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: null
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
  - input-documentation
  - input-naming
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - sveltejs/kit#tests/src/tests/popover/popover-siblings-test.svelte:PopoverSiblingsTest
  - huntabyte/bits-ui#packages/bits-ui/src/lib/internal/ssr-ids.test.svelte:SsrIdsTest
  - sveltejs/kit#tests/src/tests/accordion/accordion-nested-test.svelte:AccordionNestedTest
  - sveltejs/kit#tests/src/tests/tabs/tabs-nested-test.svelte:TabsNestedTest
  - sveltejs/kit#tests/src/tests/menubar/menubar-nested-test.svelte:MenubarNestedTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 97fd13dfd2ee
---

# Home

[← all components](../../README.md) · 57.0 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Home
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Home"]{1.000, 0.600, 0.000, 0.000, 1.000, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: searchProjects. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: searchProjects (event). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 10 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

23 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Command.Group
├─ Command.GroupHeading  "Projects"
└─ Command.GroupItems
   ├─ Item               "Search Projects..."
   │  └─ ProjectsIcon
   └─ Item               "Create New Project..."
      └─ PlusIcon
Command.Group
├─ Command.GroupHeading  "Teams"
└─ Command.GroupItems
   ├─ Item               "Search Teams..."
   │  └─ TeamsIcon
   └─ Item               "Create New Team..."
      └─ PlusIcon
Command.Group
├─ Command.GroupHeading  "Help"
└─ Command.GroupItems
   ├─ Item               "Search Docs..."
   │  └─ DocsIcon
   ├─ Item               "Send Feedback..."
   │  └─ FeedbackIcon
   └─ Item               "Contact Support"
      └─ ContactIcon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Command.GroupHeading** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Command.GroupHeading** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Command.GroupHeading** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Command.Group | `bits-ui` | _not audited_ |
| Command.GroupHeading | `bits-ui` | _not audited_ |
| Command.GroupItems | `bits-ui` | _not audited_ |
| ContactIcon | `./icons/index.js` | _not audited_ |
| DocsIcon | `./icons/index.js` | _not audited_ |
| FeedbackIcon | `./icons/index.js` | _not audited_ |
| Item | `./item.svelte` | _not audited_ |
| PlusIcon | `./icons/index.js` | _not audited_ |
| ProjectsIcon | `./icons/index.js` | _not audited_ |
| TeamsIcon | `./icons/index.js` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [VercelCommand](docs-vercelcommand.md) | 57.9 |

## How it compares

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Home: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverSiblingsTest: [0.82, 0.90]
    SsrIdsTest: [0.76, 0.76]
    AccordionNestedTest: [0.26, 0.88]
    TabsNestedTest: [0.23, 0.86]
    MenubarNestedTest: [0.17, 0.86]
    BitsConfigDirectionTest: [0.15, 0.90]
    ContextMenuNestedSubmenuTest: [0.10, 0.88]
    ContextMenuTooltipTest: [0.08, 0.88]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [PopoverSiblingsTest](../sveltejs-kit/tests-popoversiblingstest.md) |
| 0.15 | 1 | [SsrIdsTest](bits-ui-ssridstest.md) |
| 0.20 | 1 | [AccordionNestedTest](../sveltejs-kit/tests-accordionnestedtest.md) |
| 0.20 | 1 | [TabsNestedTest](../sveltejs-kit/tests-tabsnestedtest.md) |
| 0.20 | 1 | [MenubarNestedTest](../sveltejs-kit/tests-menubarnestedtest.md) |
| 0.21 | 1 | [BitsConfigDirectionTest](../sveltejs-kit/tests-bitsconfigdirectiontest.md) |
| 0.21 | 1 | [ContextMenuNestedSubmenuTest](../sveltejs-kit/tests-contextmenunestedsubmenutest.md) |
| 0.21 | 1 | [ContextMenuTooltipTest](../sveltejs-kit/tests-contextmenutooltiptest.md) |
| 0.22 | 4 | [PopoverMultipleTriggersTest](../sveltejs-kit/tests-popovermultipletriggerstest.md), [RadioGroupNestedTest](../sveltejs-kit/tests-radiogroupnestedtest.md), [ToggleGroupNestedTest](../sveltejs-kit/tests-togglegroupnestedtest.md), [ToolbarNestedTest](../sveltejs-kit/tests-toolbarnestedtest.md) |
| 0.22 | 1 | [DialogBodyPointerTest](../sveltejs-kit/tests-dialogbodypointertest.md) |
| 0.22 | 1 | [DropdownMenuShadowTest](../sveltejs-kit/tests-dropdownmenushadowtest.md) |
| 0.23 | 1 | [CommandDemo](docs-commanddemo.md) |
| 0.23 | 1 | [CommandDemoDialog](docs-commanddemodialog.md) |
| 0.23 | 1 | [DropdownMenuInitiallyOpenTest](../sveltejs-kit/tests-dropdownmenuinitiallyopentest.md) |
| 0.23 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.23 | 1 | [TooltipPopoverTest](../sveltejs-kit/tests-tooltippopovertest.md) |
| 0.24 | 1 | [ContextMenuNestedTest](../sveltejs-kit/tests-contextmenunestedtest.md) |
| 0.24 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.24 | 1 | [HomeToolbar](docs-hometoolbar.md) |
| 0.24 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](docs-popoverdemotransition.md) |
| 0.24 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |
| 0.25 | 1 | [ToggleGroupDemo](docs-togglegroupdemo.md) |
| 0.25 | 1 | [TooltipDemoTransition](docs-tooltipdemotransition.md) |
| 0.25 | 1 | [DropdownMenuDemoTransition](docs-dropdownmenudemotransition.md) |
| 0.25 | 1 | [SubCommand](docs-subcommand.md) |
| 0.25 | 1 | [CommandScrollTest](../sveltejs-kit/tests-commandscrolltest.md) |
| 0.26 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |
| 0.26 | 2 | [CommandGridTest](../sveltejs-kit/tests-commandgridtest.md), [CommandTest](../sveltejs-kit/tests-commandtest.md) |
| 0.26 | 1 | [TouchOutsideStopPropagationTest](../sveltejs-kit/tests-touchoutsidestoppropagationtest.md) |
| 0.26 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.26 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.26 | 1 | [MenubarDemo](docs-menubardemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/examples/command/vercel/home.svelte`
- Read on 2026-12-02
- Fingerprint `97fd13dfd2ee`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
