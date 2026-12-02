---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/Component.kt:ComponentQuickActionsMenu
name: ComponentQuickActionsMenu
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 65.53
dimensions:
  accessibility: 0.8667
  api-design: 0.6667
  code-quality: 0.8011
  composition: 0.375
  dependencies: 1
  documentation: 0.5
  i18n: 0.6667
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - focus-management
  - input-documentation
  - no-dead-code
  - small-files
  - style-overrides
  - test-existence
  - text-overflow-handling
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/component/Component.kt:ConfiguratorComponentMenu
  - huntabyte/bits-ui#docs/src/lib/components/docs-pager.svelte:DocsPager
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-controlled-trigger-id.svelte:TooltipDemoControlledTriggerId
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/ComponentItem.kt:ComponentItemWidthPreview
  - sveltejs/kit#tests/src/tests/dialog/dialog-shadow-root-test.svelte:DialogShadowRootTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 89b991d6d49b
---

# ComponentQuickActionsMenu

[← all components](../../README.md) · 65.5 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ComponentQuickActionsMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ComponentQuickActionsMenu"]{0.867, 1.000, 0.667, 0.500, 0.000, 0.333, 0.801, 1.000, 0.667, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 87% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 80% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: component, expanded, onDismissRequest. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 21% | The component is small enough to read in one sitting. | The component is 776 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Dead code | Code Quality | 60% | The component holds no code that can never run or is never used. | Remove the 2 piece(s) of dead code — statements that can never run, and private declarations nothing uses. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 3 deep: 3 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
DropdownMenu
├─ DropdownMenuItem  clickable
│  ├─ Text           text from i18n
│  └─ Icon
├─ DropdownMenuItem  clickable
│  ├─ Text           text from i18n
│  └─ Icon
└─ DropdownMenuItem  clickable
   ├─ Text           text from i18n
   └─ Icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **DropdownMenuItem** — Interactive, with no accessible name.
- (!) **DropdownMenuItem** — Interactive, with no accessible name.
- (!) **DropdownMenuItem** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ComponentQuickActionsMenu
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComponentQuickActionsMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguratorComponentMenu: [0.82, 0.51]
    DocsPager: [0.14, 0.30]
    TooltipDemoControlledTriggerId: [0.12, 0.38]
    ComponentItemWidthPreview: [0.12, 0.68]
    DialogShadowRootTest: [0.11, 0.90]
    DialogDemo: [0.10, 0.25]
    DataAttrsValueContentMobile: [0.09, 0.30]
    ConditionalPortal: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [ConfiguratorComponentMenu](spark-catalog-configuratorcomponentmenu.md) |
| 0.41 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.41 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.41 | 1 | [ComponentItemWidthPreview](spark-catalog-componentitemwidthpreview.md) |
| 0.41 | 1 | [DialogShadowRootTest](../sveltejs-kit/tests-dialogshadowroottest.md) |
| 0.42 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.42 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.43 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.43 | 1 | [ScrollAreaDemo](../huntabyte-bits-ui/docs-scrollareademo.md) |
| 0.43 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.43 | 1 | [Toc](../huntabyte-bits-ui/docs-toc.md) |
| 0.43 | 1 | [ToolbarDemo](../huntabyte-bits-ui/docs-toolbardemo.md) |
| 0.43 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.43 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.43 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.43 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) |
| 0.43 | 1 | [DocPageHeader](../huntabyte-bits-ui/docs-docpageheader.md) |
| 0.43 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.43 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.43 | 1 | [RadioGroupFormResetTest](../sveltejs-kit/tests-radiogroupformresettest.md) |
| 0.43 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.43 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.43 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.43 | 1 | [DismissIcon](spark-dismissicon.md) |
| 0.43 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.44 | 1 | [PanelPicker](../ant-design-ant-design/antd-panelpicker.md) |
| 0.44 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.44 | 1 | [CheckboxTest](../sveltejs-kit/tests-checkboxtest.md) |
| 0.44 | 1 | [DialogDemoNested](../huntabyte-bits-ui/docs-dialogdemonested.md) |
| 0.44 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.44 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.44 | 2 | [ColorHsbInput](../ant-design-ant-design/antd-colorhsbinput.md), [ColorRgbInput](../ant-design-ant-design/antd-colorrgbinput.md) |
| 0.44 | 1 | [CollapsibleTest](../sveltejs-kit/tests-collapsibletest.md) |
| 0.44 | 1 | [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md) |
| 0.44 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |
| 0.44 | 1 | [CollapsibleForceMountTest](../sveltejs-kit/tests-collapsibleforcemounttest.md) |
| 0.44 | 1 | [TooltipTriggerDetachTest](../sveltejs-kit/tests-tooltiptriggerdetachtest.md) |
| 0.44 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/Component.kt`
- Read on 2026-12-02
- Fingerprint `89b991d6d49b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
