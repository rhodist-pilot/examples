---
component: huntabyte/bits-ui#docs/src/lib/components/demo-code-tabs.svelte:DemoCodeTabs
name: DemoCodeTabs
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 65.33
dimensions:
  accessibility: 1
  api-design: 0.9063
  code-quality: 0.9375
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.7363
  resilience: 0.4
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - light-dependencies
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demo-code-container.svelte:DemoCodeContainer
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/theme-switcher.svelte:ThemeSwitcher
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/raycast/item.svelte:Item
  - sveltejs/kit#tests/src/tests/accordion/accordion-hidden-until-found-test.svelte:AccordionHiddenUntilFoundTest
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/raycast/sub-item.svelte:SubItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6a00d144be9b
---

# DemoCodeTabs

[← all components](../../README.md) · 65.3 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DemoCodeTabs
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DemoCodeTabs"]{1.000, 1.000, 0.906, 0.000, 0.000, 0.736, 0.938, 1.000, 0.000, 0.400, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 91% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 74% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, open, ref, onValueChange, items, expandable, variant, children. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency weight | Performance | 47% | The component delivers little code from outside its own repository. | The component delivers 111.6 KB of code from outside its repository, most of it from tailwind-merge, phosphor-svelte, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

15 elements, nested 5 deep: 1 interactive, 8 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
Tabs.Root
├─ div                        when variant is 'preview' or open is true
│  ├─ Tabs.List
│  │  └─ Tabs.Trigger         when items is true
│  │     └─ span              text from computed
│  └─ div
│     ├─ Collapsible.Trigger  "Code"  ·  when expandable is true
│     └─ button               name "Copy"  ·  aria-label="Copy"
│        ├─ CopySimple        when copyToClipboard is false or copyToClipboard.isCopied is false
│        └─ Check             when copyToClipboard is true and copyToClipboard.isCopied is true
├─ div                        when variant is 'preview' or open is true
│  └─ slot                    slot: default
├─ Collapsible.Trigger        "Expand Code"  ·  when variant is not 'preview' and open is false
└─ div                        when variant is not 'preview' and open is false
   └─ slot                    slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Collapsible.Trigger** — Text written directly into the component, not through translation.
- (i) **Collapsible.Trigger** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Check | `phosphor-svelte/lib/Check` | _not audited_ |
| [Collapsible.Trigger](../leboncoin-spark-web/spark-ui-components-collapsible-trigger.md) | `bits-ui` | 84.5 |
| [CopySimple](../haruaki07-phosphor-svelte/c/phosphor-svelte-copysimple.md) | `phosphor-svelte/lib/CopySimple` | 58.8 |
| [Tabs.List](../leboncoin-spark-web/spark-ui-components-tabs-list.md) | `bits-ui` | 82.7 |
| Tabs.Root | `bits-ui` | _not audited_ |
| [Tabs.Trigger](../leboncoin-spark-web/spark-ui-components-tabs-trigger.md) | `bits-ui` | 83.1 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [DemoCodeContainer](docs-democodecontainer.md) | 60.4 |

## How it compares

```mermaid
quadrantChart
    title DemoCodeTabs
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DemoCodeTabs: [0.93, 0.50] radius: 8, color: #1a7f37
    DemoCodeContainer: [0.82, 0.33]
    ThemeSwitcher: [0.57, 0.47]
    Item · docs: [0.30, 0.30]
    AccordionHiddenUntilFoundTest: [0.20, 0.90]
    SubItem: [0.16, 0.30]
    AccordionMultiHiddenUntilFoundTest: [0.12, 0.90]
    CssVarsTable: [0.10, 0.32]
    Item · docs: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [DemoCodeContainer](docs-democodecontainer.md) |
| 0.39 | 1 | [ThemeSwitcher](docs-themeswitcher.md) |
| 0.41 | 1 | [Item · docs](docs-docs-src-lib-components-examples-command-raycast-item-item.md) |
| 0.41 | 1 | [AccordionHiddenUntilFoundTest](../sveltejs-kit/tests-accordionhiddenuntilfoundtest.md) |
| 0.41 | 1 | [SubItem](docs-subitem.md) |
| 0.42 | 1 | [AccordionMultiHiddenUntilFoundTest](../sveltejs-kit/tests-accordionmultihiddenuntilfoundtest.md) |
| 0.42 | 1 | [CssVarsTable](docs-cssvarstable.md) |
| 0.42 | 1 | [Item · docs](docs-docs-src-lib-components-examples-command-vercel-item-item.md) |
| 0.42 | 1 | [PropsTable](docs-propstable.md) |
| 0.42 | 1 | [ApiSection](docs-apisection.md) |
| 0.42 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.42 | 1 | [Combobox](docs-combobox.md) |
| 0.42 | 1 | [NavigationMenuTrigger](bits-ui-navigationmenutrigger.md) |
| 0.42 | 1 | [Dropdown.Trigger](../leboncoin-spark-web/spark-ui-components-dropdown-trigger.md) |
| 0.42 | 1 | [Tag](../acme-design-system/fixture-feature-unshipped-demo-tag.md) |
| 0.42 | 1 | [DataAttrsTable](docs-dataattrstable.md) |
| 0.42 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.42 | 1 | [DialogDemoCustom](docs-dialogdemocustom.md) |
| 0.42 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.42 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.42 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.43 | 1 | [Banner](../vendor-ui-kit/vendor-ui-kit-banner.md) |
| 0.43 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.43 | 1 | [StatusProvider](../ant-design-ant-design/antd-statusprovider.md) |
| 0.43 | 1 | [Chip](../acme-design-system/fixture-feature-npm-peers-chip.md) |
| 0.43 | 1 | [SidebarNavItems](docs-sidebarnavitems.md) |
| 0.43 | 1 | [ScrollAreaDemoCustom](docs-scrollareademocustom.md) |
| 0.43 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.43 | 1 | [SelectValueLabelPersistTest](../sveltejs-kit/tests-selectvaluelabelpersisttest.md) |
| 0.43 | 1 | [SidebarNavMainItems](docs-sidebarnavmainitems.md) |
| 0.43 | 1 | [TooltipDemoGroup](docs-tooltipdemogroup.md) |
| 0.43 | 1 | [TooltipDemoControlledTriggerId](docs-tooltipdemocontrolledtriggerid.md) |
| 0.43 | 1 | [WaTimelineItem](../shoelace-style-webawesome/awesome-me-webawesome-watimelineitem.md) |
| 0.43 | 2 | [MenubarTrigger](bits-ui-menubartrigger.md), [SelectTrigger](bits-ui-selecttrigger.md) |
| 0.43 | 1 | [MenuTrigger](bits-ui-menutrigger.md) |
| 0.44 | 1 | [SelectValueLabelPersistSingleTest](../sveltejs-kit/tests-selectvaluelabelpersistsingletest.md) |
| 0.44 | 1 | [AlertDialogProvider](../leboncoin-spark-web/spark-ui-components-alertdialogprovider.md) |
| 0.44 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demo-code-tabs.svelte`
- Read on 2026-12-02
- Fingerprint `6a00d144be9b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
