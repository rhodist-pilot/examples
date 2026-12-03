---
component: NG-ZORRO/ng-zorro-antd#components/radio/radio-group.component.ts:NzRadioGroup
name: NzRadioGroup
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 72.4
dimensions:
  accessibility: null
  api-design: 0.9
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 0.5
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-cell.ts:NzListItemExtra
  - vuejs/router#dist/vue-router.mjs:RouterView
  - vuejs/router#dist/vue-router.mjs:RouterView
  - NG-ZORRO/ng-zorro-antd#components/form/form-item.component.ts:NzFormItem
  - tusen-ai/naive-ui#src/loading-bar/src/LoadingBarProvider.tsx:LoadingBarProvider
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1109bc7a394a
---

# NzRadioGroup

[← all components](../../README.md) · 72.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzRadioGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzRadioGroup"]{1.000, 0.900, 0.000, 0.440, 0.595, 0.917, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDisabled, nzButtonStyle, nzSize, nzName. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 27% | Raw bundle is 37926 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-radio-group
└─ ng-content   slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-radio-group** — Rhodist could not tell what kind of element \<nz-radio-group> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzRadioGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzRadioGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemExtra: [0.82, 0.43]
    RouterView · vue-router +1 tied: [0.59, 0.18]
    NzFormItem: [0.37, 0.37]
    LoadingBarProvider: [0.31, 0.10]
    RootCmp: [0.24, 0.20]
    CollapseItemContent: [0.18, 0.26]
    NzAvatarGroup +10 tied: [0.14, 0.62]
    NzUploadBtn: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.20 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.21 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.21 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.22 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.22 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.22 | 11 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md), [NzFormSplit](ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.23 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.23 | 1 | [ThemeEditor](../tusen-ai-naive-ui/naive-ui-themeeditor.md) |
| 0.23 | 1 | [NzListItemAction](ng-zorro-antd-nzlistitemaction.md) |
| 0.23 | 1 | [BaseAnchor](../tusen-ai-naive-ui/naive-ui-baseanchor.md) |
| 0.23 | 1 | [NotificationEnvironment](../tusen-ai-naive-ui/naive-ui-notificationenvironment.md) |
| 0.23 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.23 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.24 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.24 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.24 | 1 | [InfiniteScroll](../tusen-ai-naive-ui/naive-ui-infinitescroll.md) |
| 0.24 | 1 | [FormLabel](../radix-ui-primitives/radix-ui-react-form-formlabel.md) |
| 0.24 | 1 | [NDialogEnvironment](../tusen-ai-naive-ui/naive-ui-ndialogenvironment.md) |
| 0.24 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.24 | 1 | [NzSubmenuInlineChild](ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.24 | 1 | [FormMessage](../radix-ui-primitives/radix-ui-react-form-formmessage.md) |
| 0.24 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.24 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.24 | 5 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/radio/radio-group.component.ts`
- Read on 2026-12-02
- Fingerprint `1109bc7a394a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
