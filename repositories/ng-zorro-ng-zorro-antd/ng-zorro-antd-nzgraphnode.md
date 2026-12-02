---
component: NG-ZORRO/ng-zorro-antd#components/graph/graph-node.component.ts:NzGraphNode
name: NzGraphNode
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 70.02
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.8739
  resilience: 0
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-edge.component.ts:NzGraphEdge
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/tooltip/tooltip.tsx:Tooltip
  - NG-ZORRO/ng-zorro-antd#components/select/option.component.ts:NzOption
  - angular/angular#fesm2022/testing.mjs:RootCmp
  - NG-ZORRO/ng-zorro-antd#components/tabs/tab-add-button.component.ts:NzTabAddButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b47bfaf456e3
---

# NzGraphNode

[← all components](../../README.md) · 70.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzGraphNode
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzGraphNode"]{1.000, 0.800, 0.000, 0.400, 0.874, 0.938, 1.000, 1.000, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 87% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: node, customTemplate. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
[nz-graph-node]
└─ :svg:g
   ├─ :svg:ng-container  when customTemplate is true
   ├─ :svg:rect          when customTemplate is false
   └─ :svg:text          text from prop  ·  when customTemplate is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **\[nz-graph-node]** — Rhodist could not tell what kind of element <\[nz-graph-node]> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:ng-container** — Rhodist could not tell what kind of element <:svg:ng-container> is.
- (~) **:svg:rect** — Rhodist could not tell what kind of element <:svg:rect> is.
- (~) **:svg:text** — Rhodist could not tell what kind of element <:svg:text> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzGraphNode
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzGraphNode: [0.93, 0.50] radius: 8, color: #1a7f37
    NzGraphEdge: [0.82, 0.50]
    Tooltip · headlessui/react: [0.15, 0.32]
    NzOption: [0.14, 0.60]
    RootCmp: [0.13, 0.12]
    NzTabAddButton +1 tied: [0.13, 0.90]
    Accordion: [0.13, 0.53]
    NzLayout: [0.12, 0.63]
    NzOptionItemGroup: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.22 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.22 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.22 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.22 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.22 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.22 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.23 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.23 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.23 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.23 | 1 | [Transition](../tailwindlabs-headlessui/headlessui-react-transition.md) |
| 0.24 | 1 | [Form](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.24 | 1 | [Skeleton.Circle](../leboncoin-spark-web/spark-ui-components-skeleton-circle.md) |
| 0.24 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.24 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.24 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.24 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.24 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.24 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.24 | 1 | [Popover](../tailwindlabs-headlessui/headlessui-react-popover.md) |
| 0.24 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.24 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.24 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.25 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.25 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.25 | 1 | [Tooltip · antd](../ant-design-ant-design/antd-tooltip.md) |
| 0.25 | 1 | [FormMessage](../radix-ui-primitives/radix-ui-react-form-formmessage.md) |
| 0.25 | 1 | [TextareaGroup](../leboncoin-spark-web/spark-ui-components-textareagroup.md) |
| 0.25 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.25 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.25 | 1 | [FormLabel](../radix-ui-primitives/radix-ui-react-form-formlabel.md) |
| 0.25 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.25 | 1 | [BaseAnchor](../tusen-ai-naive-ui/naive-ui-baseanchor.md) |
| 0.25 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/graph/graph-node.component.ts`
- Read on 2026-12-02
- Fingerprint `b47bfaf456e3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
