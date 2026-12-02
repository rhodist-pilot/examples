---
component: acme/design-system#feature-lit-base-class/src/internal/acme-element.ts:AcmeElement
name: AcmeElement
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.2.0
score: 74.91
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.6429
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - edge-case-coverage
  - import-hygiene
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
similar:
  - acme/design-system#feature-lit-base-class/src/internal/form-element.ts:AcmeFormElement
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/dialog-with-shadow-children.tsx:MyCustomElement
  - tusen-ai/naive-ui#src/data-table/src/HeaderButton/RenderSorter.ts:RenderSorter
  - tusen-ai/naive-ui#src/_internal/menu-mask/src/MenuMask.tsx:MenuMask
  - tusen-ai/naive-ui#src/_internal/select-menu/src/SelectGroupHeader.tsx:SelectGroupHeader
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: dc6b01034462
---

# AcmeElement

[← all components](../../README.md) · 74.9 · lit · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AcmeElement
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AcmeElement"]{1.000, 0.600, 0.643, 0.000, 1.000, 0.938, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 11 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 64%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 2 · 1 could not be checked | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: dir. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility), Composed content (Composition & Integration).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title AcmeElement
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AcmeElement: [0.93, 0.50] radius: 8, color: #1a7f37
    AcmeFormElement: [0.82, 0.56]
    MyCustomElement: [0.81, 0.24]
    RenderSorter: [0.43, 0.22]
    MenuMask: [0.24, 0.24]
    SelectGroupHeader +1 tied: [0.20, 0.10]
    DropdownGroupHeader: [0.13, 0.33]
    RenderFilter: [0.08, 0.32]
    MockList +3 tied: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 1 | [AcmeFormElement](fixture-feature-lit-base-class-acmeformelement.md) |
| 0.04 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.08 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.10 | 1 | [MenuMask](../tusen-ai-naive-ui/naive-ui-menumask.md) |
| 0.10 | 2 | [SelectGroupHeader](../tusen-ai-naive-ui/naive-ui-selectgroupheader.md), [SelectOption](../tusen-ai-naive-ui/naive-ui-selectoption.md) |
| 0.11 | 1 | [DropdownGroupHeader](../tusen-ai-naive-ui/naive-ui-dropdowngroupheader.md) |
| 0.11 | 1 | [RenderFilter](../tusen-ai-naive-ui/naive-ui-renderfilter.md) |
| 0.11 | 4 | [MockList](../react-component-virtual-list/rc-component-virtual-list-mocklist.md), [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.12 | 1 | [NModalProvider](../tusen-ai-naive-ui/naive-ui-nmodalprovider.md) |
| 0.12 | 2 | [IconSwitchTransition](../tusen-ai-naive-ui/naive-ui-iconswitchtransition.md), [Wrapper](../tusen-ai-naive-ui/naive-ui-wrapper.md) |
| 0.12 | 1 | [ComponentAnatomy](../shoelace-style-webawesome/awesome-me-webawesome-componentanatomy.md) |
| 0.13 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.13 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.13 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.13 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.13 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.13 | 1 | [NDialogProvider](../tusen-ai-naive-ui/naive-ui-ndialogprovider.md) |
| 0.14 | 10 | [AccordionHeader](../mui-base-ui/base-ui-react-accordionheader.md), [ComboboxArrow](../mui-base-ui/base-ui-react-comboboxarrow.md), [ComboboxBackdrop](../mui-base-ui/base-ui-react-comboboxbackdrop.md), [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md), [ComboboxInputGroup](../mui-base-ui/base-ui-react-comboboxinputgroup.md), [ComboboxLabel](../mui-base-ui/base-ui-react-comboboxlabel.md) and 4 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 10. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-lit-base-class/src/internal/acme-element.ts`
- Read on 2026-12-02
- Fingerprint `dc6b01034462`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
