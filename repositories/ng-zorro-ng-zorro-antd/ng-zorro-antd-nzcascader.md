---
component: NG-ZORRO/ng-zorro-antd#components/cascader/cascader.component.ts:NzCascader
name: NzCascader
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@laffery"
ownerSource: codeowners
version: 22.2.1
score: 63.5
dimensions:
  accessibility: 0.4211
  api-design: 0.7786
  code-quality: 0.5562
  composition: 1
  dependencies: 1
  documentation: 0.0143
  i18n: 0
  performance: 0.2373
  resilience: 0.53
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 24
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - form-field-name
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - light-dependencies
  - lint-compliance
  - loading-state-handling
  - pluralization
  - required-annotations
  - semantic-elements
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/tree-select/tree-select.component.ts:NzTreeSelect
  - NG-ZORRO/ng-zorro-antd#components/time-picker/time-picker.component.ts:NzTimePicker
  - NG-ZORRO/ng-zorro-antd#components/mention/mention.component.ts:NzMention
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/carousel/carousel.component.ts:NzCarousel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0628ec2e0934
---

# NzCascader

[← all components](../../README.md) · 63.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@laffery](https://github.com/laffery) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCascader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzCascader"]{0.421, 1.000, 0.779, 0.014, 0.831, 0.237, 0.556, 1.000, 0.000, 0.530, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 6 | 42%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 78% |
| Documentation | 0.10 | 70% | 0 of 6 | 1%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 1 of 5 | 24%, below threshold |
| Code Quality | 0.08 | 70% | 3 of 7 | 56%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 53% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 40 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Required annotations | Accessibility | 0% | Every element whose role or grouping requires something alongside it declares it. | Declare what each role requires alongside it, and give an element that groups its children a label of its own in place of theirs. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 334717 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 48988 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1124 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default, loading. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 5% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzOpen, nzOptions, nzOptionRender, nzShowInput, nzShowArrow, nzAllowClear, nzAutoFocus, nzChangeOnSelect, nzDisabled, nzColumnClassName, nzExpandTrigger, nzValueProperty, nzLabelProperty, nzLabelRender, nzVariant, nzNotFoundContent, nzSize, nzBackdrop, nzShowSearch, nzPlaceHolder, nzMenuClassName, nzMenuStyle, nzStatus, nzMultiple, nzMaxTagCount, nzPlacement, nzTriggerAction, nzChangeOn, nzLoadData, nzPrefix, nzSuffixIcon, nzExpandIcon, nzPopupRender, onNzVisibleChange, onNzOpenChange, onNzSelectionChange, onNzRemoved, onNzClear. |
| Complexity | Code Quality | 30% | No function in the component is too complex to follow. | The most complex function scores 24 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Dependency weight | Performance | 35% | The component delivers little code from outside its own repository. | The component delivers 184.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 19 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Lint violations | Code Quality | 55% | The component's code meets the organization's lint rules. | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Semantic elements | Accessibility | 67% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/cascader/cascader.component.ts:779` | `no-unused-expressions` | error | Expected expression to be used |
| `components/cascader/cascader.component.ts:968` | `no-unused-expressions` | error | Expected expression to be used |
| `components/cascader/cascader.component.ts:1040` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

27 elements, nested 6 deep: 3 interactive, 16 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-cascader
├─ div                            when nzShowInput is true
│  ├─ div                         when nzPrefix is true
│  └─ span
│     ├─ div                      when nzMultiple is true
│     │  ├─ div
│     │  │  └─ nz-select-item
│     │  ├─ div                   when selectedNodes.length is greater than nzMaxTagCount
│     │  │  └─ nz-select-item
│     │  └─ div
│     │     └─ nz-select-search
│     ├─ nz-select-search         when nzMultiple is false
│     ├─ nz-select-item           when showLabelRender is true
│     └─ nz-select-placeholder    when showPlaceholder is true
├─ span                           when nzShowArrow is true
│  ├─ nz-icon                     when isLoading is false
│  ├─ nz-icon                     when isLoading is true
│  └─ nz-form-item-feedback-icon  when hasFeedback is true and status is true
├─ nz-select-clear                when clearIconVisible is true
├─ ng-content                     slot: default
├─ div                            conditionally
└─ div                            conditionally
   ├─ ul                          when shouldShowEmpty is true
   │  └─ li
   │     └─ nz-embed-empty
   └─ ul                          when shouldShowEmpty is false  ·  role="menuitemcheckbox"
      └─ li
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **nz-cascader** — Responds to pointer input but not to the keyboard.
- (~) **nz-cascader** — Rhodist could not tell what kind of element \<nz-cascader> is.
- (~) **nz-select-item** — Rhodist could not tell what kind of element \<nz-select-item> is.
- (~) **nz-select-item** — Rhodist could not tell what kind of element \<nz-select-item> is.
- (~) **nz-select-search** — Rhodist could not tell what kind of element \<nz-select-search> is.
- (~) **nz-select-search** — Rhodist could not tell what kind of element \<nz-select-search> is.
- (~) **nz-select-item** — Rhodist could not tell what kind of element \<nz-select-item> is.
- (~) **nz-select-placeholder** — Rhodist could not tell what kind of element \<nz-select-placeholder> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-form-item-feedback-icon** — Rhodist could not tell what kind of element \<nz-form-item-feedback-icon> is.
- (~) **nz-select-clear** — Rhodist could not tell what kind of element \<nz-select-clear> is.
- (~) **nz-embed-empty** — Rhodist could not tell what kind of element \<nz-embed-empty> is.
- (!) **ul** — Interactive, with no accessible name.
- (!) **ul** — Responds to pointer input but not to the keyboard.
- (!) **li** — Interactive, with no accessible name.
- (!) **li** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCascader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCascader: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeSelect: [0.82, 0.56]
    NzTimePicker: [0.47, 0.68]
    NzMention: [0.41, 0.65]
    NzUpload: [0.19, 0.36]
    NzCarousel: [0.16, 0.90]
    NzTransferList: [0.13, 0.73]
    NzDatePicker: [0.12, 0.79]
    NzSubMenu: [0.08, 0.88]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [NzTreeSelect](ng-zorro-antd-nztreeselect.md) |
| 0.50 | 1 | [NzTimePicker](ng-zorro-antd-nztimepicker.md) |
| 0.51 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.54 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.54 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.55 | 1 | [NzTransferList](ng-zorro-antd-nztransferlist.md) |
| 0.55 | 1 | [NzDatePicker](ng-zorro-antd-nzdatepicker.md) |
| 0.56 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.56 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.56 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.56 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.56 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.57 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.57 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.59 | 1 | [NzInputNumber](ng-zorro-antd-nzinputnumber.md) |
| 0.59 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.59 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.60 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.60 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.60 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.60 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.60 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.60 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.60 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.60 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.61 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.61 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.61 | 1 | [NzHashCode](ng-zorro-antd-nzhashcode.md) |
| 0.61 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.61 | 1 | [NzSelect](ng-zorro-antd-nzselect.md) |
| 0.61 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.61 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.61 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.62 | 1 | [NzTable](ng-zorro-antd-nztable.md) |
| 0.62 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.62 | 1 | [NzNotification](ng-zorro-antd-nznotification.md) |
| 0.62 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.62 | 1 | [NzSegmented](ng-zorro-antd-nzsegmented.md) |
| 0.62 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.62 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |

## Where these numbers came from

- Source: `components/cascader/cascader.component.ts`
- Read on 2026-12-02
- Fingerprint `0628ec2e0934`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
