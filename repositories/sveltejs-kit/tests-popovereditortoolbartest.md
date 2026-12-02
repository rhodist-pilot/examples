---
component: sveltejs/kit#tests/src/tests/popover/popover-editor-toolbar-test.svelte:PopoverEditorToolbarTest
name: PopoverEditorToolbarTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 69.5
dimensions:
  accessibility: 0.7647
  api-design: 0.5
  code-quality: 1
  composition: 0.3
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: null
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - form-field-name
  - form-integration
  - state-coverage
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-safe-polygon-intermediate-target-test.svelte:TooltipSafePolygonIntermediateTargetTest
  - sveltejs/kit#tests/src/tests/label/label-test.svelte:LabelTest
  - sveltejs/kit#tests/src/tests/dropdown-menu/dropdown-menu-tooltip-trigger-test.svelte:DropdownMenuTooltipTriggerTest
  - sveltejs/kit#tests/src/tests/utilities/focus-scope/focus-scope-scroll-test.svelte:FocusScopeScrollTest
  - sveltejs/kit#tests/src/tests/avatar/avatar-test.svelte:AvatarTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9ac2439f9e78
---

# PopoverEditorToolbarTest

[← all components](../../README.md) · 69.5 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PopoverEditorToolbarTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverEditorToolbarTest"]{0.765, 1.000, 0.500, 0.000, 0.831, 1.000, 1.000, 1.000, 0.000, 0.300, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 76%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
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
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
main
├─ input
└─ Popover.Root
   ├─ Popover.Trigger  "trigger"
   └─ Popover.Content
      └─ button        name "inside"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.
- (i) **Popover.Trigger** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Popover.Content](../leboncoin-spark-web/spark-ui-components-popover-content.md) | `bits-ui` | 79.6 |
| Popover.Root | `bits-ui` | _not audited_ |
| [Popover.Trigger](../leboncoin-spark-web/spark-ui-components-popover-trigger.md) | `bits-ui` | 77.3 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PopoverEditorToolbarTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopoverEditorToolbarTest: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipSafePolygonIntermediateTargetTest: [0.82, 0.75]
    LabelTest: [0.72, 0.23]
    DropdownMenuTooltipTriggerTest: [0.55, 0.75]
    FocusScopeScrollTest: [0.36, 0.72]
    AvatarTest: [0.20, 0.37]
    SwitchTest: [0.19, 0.90]
    ToggleTest: [0.10, 0.90]
    MeterTest +1 tied: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [TooltipSafePolygonIntermediateTargetTest](tests-tooltipsafepolygonintermediatetargettest.md) |
| 0.17 | 1 | [LabelTest](tests-labeltest.md) |
| 0.17 | 1 | [DropdownMenuTooltipTriggerTest](tests-dropdownmenutooltiptriggertest.md) |
| 0.18 | 1 | [FocusScopeScrollTest](tests-focusscopescrolltest.md) |
| 0.19 | 1 | [AvatarTest](tests-avatartest.md) |
| 0.19 | 1 | [SwitchTest](tests-switchtest.md) |
| 0.20 | 1 | [ToggleTest](tests-toggletest.md) |
| 0.20 | 2 | [MeterTest](tests-metertest.md), [ProgressTest](tests-progresstest.md) |
| 0.20 | 2 | [ComboboxTriggerInputTest](tests-comboboxtriggerinputtest.md), [SelectChildTriggerTest](tests-selectchildtriggertest.md) |
| 0.20 | 1 | [TooltipSingletonEdgeTest](tests-tooltipsingletonedgetest.md) |
| 0.20 | 1 | [TooltipSingletonControlledTest](tests-tooltipsingletoncontrolledtest.md) |
| 0.21 | 1 | [TooltipTetherTest](tests-tooltiptethertest.md) |
| 0.23 | 1 | [NavigationMenuForceMountTest](tests-navigationmenuforcemounttest.md) |
| 0.23 | 1 | [CollapsibleTest](tests-collapsibletest.md) |
| 0.23 | 2 | [ToggleGroupMultiTest](tests-togglegroupmultitest.md), [ToggleGroupTest](tests-togglegrouptest.md) |
| 0.24 | 1 | [CollapsibleForceMountTest](tests-collapsibleforcemounttest.md) |
| 0.24 | 1 | [MenubarTest](tests-menubartest.md) |
| 0.24 | 1 | [DialogShadowRootTest](tests-dialogshadowroottest.md) |
| 0.24 | 1 | [PopoverHoverTest](tests-popoverhovertest.md) |
| 0.24 | 1 | [RatingGroupTest](tests-ratinggrouptest.md) |
| 0.25 | 1 | [LinkPreviewTest](tests-linkpreviewtest.md) |
| 0.25 | 1 | [SelectValueLabelPersistSingleTest](tests-selectvaluelabelpersistsingletest.md) |
| 0.25 | 1 | [LinkPreviewForceMountTest](tests-linkpreviewforcemounttest.md) |
| 0.25 | 1 | [ToolbarTest](tests-toolbartest.md) |
| 0.25 | 1 | [TooltipForceMountTest](tests-tooltipforcemounttest.md) |
| 0.25 | 1 | [TooltipScrollContainerTest](tests-tooltipscrollcontainertest.md) |
| 0.26 | 1 | [SelectValueLabelPersistTest](tests-selectvaluelabelpersisttest.md) |
| 0.26 | 1 | [TooltipTriggerTeardownTest](tests-tooltiptriggerteardowntest.md) |
| 0.26 | 1 | [PopoverOverlayTest](tests-popoveroverlaytest.md) |
| 0.26 | 1 | [TabsTest](tests-tabstest.md) |
| 0.26 | 1 | [RadioGroupTest](tests-radiogrouptest.md) |
| 0.26 | 1 | [CollapsibleReplacementTest](tests-collapsiblereplacementtest.md) |
| 0.27 | 1 | [PopoverTest](tests-popovertest.md) |
| 0.27 | 1 | [PinInputTest](tests-pininputtest.md) |
| 0.27 | 1 | [CollapsibleHiddenUntilFoundTest](tests-collapsiblehiddenuntilfoundtest.md) |
| 0.27 | 1 | [DialogSingleFocusableTest](tests-dialogsinglefocusabletest.md) |
| 0.27 | 1 | [TooltipTest](tests-tooltiptest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/popover/popover-editor-toolbar-test.svelte`
- Read on 2026-12-02
- Fingerprint `9ac2439f9e78`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
