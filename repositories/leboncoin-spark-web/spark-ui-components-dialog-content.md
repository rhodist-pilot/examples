---
component: leboncoin/spark-web#packages/components/src/dialog/DialogContent.tsx:Dialog.Content
name: Dialog.Content
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 80.44
dimensions:
  accessibility: 1
  api-design: 0.9167
  code-quality: 0.9167
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.6875
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/drawer/DrawerContent.tsx:Drawer.Content
  - mui/base-ui#menu/filter-root/MenuFilterPopup.mjs:MenuFilterPopup
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogOverlay.tsx:AlertDialog.Overlay
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogTitle.tsx:AlertDialog.Title
  - leboncoin/spark-web#packages/components/src/chip/ChipLeadingIcon.tsx:Chip.LeadingIcon
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 17c1906327ce
---

# Dialog.Content

[← all components](../../README.md) · 80.4 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dialog.Content
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dialog.Content"]{1.000, 1.000, 0.917, 0.688, 0.700, 0.167, 0.917, 0.635, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 3 · 1 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 24% | The component delivers 319.4 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, use-sync-external-store. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BaseDialog.Popup  role="dialog"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BaseDialog.Popup | `@base-ui/react/dialog` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yDialog](spark-a11ydialog.md) | 52.9 |
| [DialogDemoCustom](../huntabyte-bits-ui/docs-dialogdemocustom.md) | 54.2 |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dialog-page-page.md) | 57.5 |
| [CommandDemoDialog](../huntabyte-bits-ui/docs-commanddemodialog.md) | 57.5 |
| [DialogDemoNested](../huntabyte-bits-ui/docs-dialogdemonested.md) | 57.5 |
| [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) | 58.7 |
| [Search](../huntabyte-bits-ui/docs-docs-src-lib-components-search-search.md) | 60.3 |
| [DialogForm](spark-dialogform.md) | 60.8 |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | 61.2 |
| [DropdownWithinDialog](spark-dropdownwithindialog.md) | 61.2 |
| [DialogAlertDialogNestedTest](../sveltejs-kit/tests-dialogalertdialognestedtest.md) | 70.2 |
| [DialogIntegrationTest](../sveltejs-kit/tests-dialogintegrationtest.md) | 70.2 |
| [DialogNestedTest](../sveltejs-kit/tests-dialognestedtest.md) | 70.2 |
| [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md) | 70.2 |
| [DialogScrollbarGutterTest](../sveltejs-kit/tests-dialogscrollbarguttertest.md) | 70.2 |
| [DialogSingleFocusableTest](../sveltejs-kit/tests-dialogsinglefocusabletest.md) | 70.2 |
| [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) | 70.2 |
| [ContextMenuIntegrationTest](../sveltejs-kit/tests-contextmenuintegrationtest.md) | 70.6 |
| [FocusScopeScrollTest](../sveltejs-kit/tests-focusscopescrolltest.md) | 72.9 |
| [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) | 74.1 |
| [DialogBodyPointerTest](../sveltejs-kit/tests-dialogbodypointertest.md) | 75.6 |
| [DialogForceMountTest](../sveltejs-kit/tests-dialogforcemounttest.md) | 76.0 |
| [DialogTest](../sveltejs-kit/tests-dialogtest.md) | 76.0 |
| [DialogShadowRootTest](../sveltejs-kit/tests-dialogshadowroottest.md) | 76.5 |

## How it compares

```mermaid
quadrantChart
    title Dialog.Content
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dialog.Content: [0.93, 0.50] radius: 8, color: #1a7f37
    Drawer.Content: [0.82, 0.40]
    MenuFilterPopup: [0.17, 0.35]
    AlertDialog.Overlay +14 tied: [0.15, 0.35]
    InputAddon: [0.14, 0.39]
    Badge +1 tied: [0.11, 0.30]
    Slot: [0.09, 0.37]
    MenuArrow +2 tied: [0.08, 0.18]
    DatePickerContent +2 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [Drawer.Content](spark-ui-components-drawer-content.md) |
| 0.22 | 1 | [MenuFilterPopup](../mui-base-ui/base-ui-react-menufilterpopup.md) |
| 0.23 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.23 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.24 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.24 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.24 | 3 | [MenuArrow](../huntabyte-bits-ui/bits-ui-menuarrow.md), [PopoverArrow](../huntabyte-bits-ui/bits-ui-popoverarrow.md), [TooltipArrow](../huntabyte-bits-ui/bits-ui-tooltiparrow.md) |
| 0.24 | 3 | [DatePickerContent](../huntabyte-bits-ui/bits-ui-datepickercontent.md), [DatePickerContentStatic](../huntabyte-bits-ui/bits-ui-datepickercontentstatic.md), [FloatingLayerArrow](../huntabyte-bits-ui/bits-ui-floatinglayerarrow.md) |
| 0.24 | 1 | [ScrollAreaCorner](../huntabyte-bits-ui/bits-ui-scrollareacorner.md) |
| 0.24 | 1 | [ScrollAreaThumb](../huntabyte-bits-ui/bits-ui-scrollareathumb.md) |
| 0.25 | 1 | [AlertDialog.Content](spark-ui-components-alertdialog-content.md) |
| 0.25 | 1 | [FormFieldMessage](spark-ui-components-formfieldmessage.md) |
| 0.25 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.25 | 1 | [NavigationMenuViewport](../huntabyte-bits-ui/bits-ui-navigationmenuviewport.md) |
| 0.25 | 1 | [Drawer.Footer](spark-ui-components-drawer-footer.md) |
| 0.25 | 1 | [SegmentedControl.Indicator](spark-ui-components-segmentedcontrol-indicator.md) |
| 0.25 | 4 | [AlertDialog.Description](spark-ui-components-alertdialog-description.md), [CheckboxIndicator](spark-ui-components-checkboxindicator.md), [Dialog.Description](spark-ui-components-dialog-description.md), [Drawer.Description](spark-ui-components-drawer-description.md) |
| 0.25 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/dialog/DialogContent.tsx`
- Read on 2026-12-02
- Fingerprint `17c1906327ce`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
