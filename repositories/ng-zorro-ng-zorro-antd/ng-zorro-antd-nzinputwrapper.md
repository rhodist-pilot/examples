---
component: NG-ZORRO/ng-zorro-antd#components/input/input-wrapper.component.ts:NzInputWrapper
name: NzInputWrapper
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 75.61
dimensions:
  accessibility: 0.7193
  api-design: 0.898
  code-quality: 0.9348
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.4905
  resilience: 0.1875
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - button-name
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - light-dependencies
  - loading-state-handling
  - null-tolerance
  - semantic-elements
  - small-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/page-header/page-header.component.ts:NzPageHeader
  - NG-ZORRO/ng-zorro-antd#components/form/form-label.component.ts:NzFormLabel
  - codesandbox/sandpack#dist/index.mjs:SandpackPreview
  - codesandbox/sandpack#dist/unstyled/index.mjs:SandpackPreview
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer-item.component.ts:FooterItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: "826053492976"
---

# NzInputWrapper

[← all components](../../README.md) · 75.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzInputWrapper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzInputWrapper"]{0.719, 1.000, 0.898, 0.000, 0.831, 0.490, 0.935, 1.000, 1.000, 0.188, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 6 | 72%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 5 | 49%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 93% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 19%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAllowClear, nzPrefix, nzSuffix, nzAddonBefore, nzAddonAfter, nzShowCount, nzCount, onNzClear. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 97570 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 29% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Keyboard operability | Accessibility | 33% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 33% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing optional inputs | Resilience & Error Handling | 38% | Every optional input can be left out without breaking the component. | Add defensive access for the 5 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 54% | The component delivers little code from outside its own repository. | The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Button names | Accessibility | 67% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

22 elements, nested 6 deep: 3 interactive, 14 shown only under a condition, and 7 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-input-wrapper
├─ span                           conditionally
│  ├─ span                        when hasAddonBefore is true
│  │  └─ ng-content               slot: nzInputAddonBefore
│  └─ span                        when hasAddonAfter is true
│     ├─ button                   when inputSearchDir is true
│     │  └─ ng-content            slot: nzInputSearchEnterButton
│     │     └─ nz-icon            when nzEnterButton is false or nzEnterButton is not a string
│     └─ ng-content               slot: nzInputAddonAfter
├─ span                           conditionally
├─ span                           when hasPrefix is true
│  └─ ng-content                  slot: nzInputPrefix
├─ span                           when hasSuffix is true
│  ├─ span                        when nzAllowClear is true  ·  role="button"
│  │  └─ ng-content               slot: nzInputClearIcon
│  │     └─ nz-icon
│  ├─ span                        text from i18n  ·  when nzShowCount is true
│  ├─ span                        when inputPasswordDir is true and inputPasswordDir.nzVisibilityToggle is true  ·  role="button"
│  │  └─ nz-icon                  when inputPasswordIconTmpl is false
│  ├─ ng-content                  slot: nzInputSuffix
│  └─ nz-form-item-feedback-icon  when hasFeedback is true and status is true
└─ ng-content                     slot: nz-input  ·  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-input-wrapper** — Rhodist could not tell what kind of element \<nz-input-wrapper> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **span** — Interactive, with no accessible name.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-form-item-feedback-icon** — Rhodist could not tell what kind of element \<nz-form-item-feedback-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzInputWrapper
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzInputWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPageHeader: [0.82, 0.38]
    NzFormLabel: [0.44, 0.28]
    SandpackPreview · codesandbox/sandpack-react +1 tied: [0.34, 0.10]
    FooterItem: [0.33, 0.35]
    NzCodeBox: [0.29, 0.21]
    NzSpin: [0.27, 0.46]
    SlideOver: [0.10, 0.34]
    NzCollapsePanel: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.39 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.40 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.40 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.40 | 1 | [NzCodeBox](ng-zorro-antd-nzcodebox.md) |
| 0.41 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.42 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.42 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.43 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.43 | 1 | [CdkTable](../angular-components/angular-cdk-cdktable.md) |
| 0.43 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.43 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.44 | 1 | [ComponentMeta](ng-zorro-antd-componentmeta.md) |
| 0.44 | 1 | [WaStep](../shoelace-style-webawesome/awesome-me-webawesome-wastep.md) |
| 0.44 | 1 | [App](ng-zorro-antd-app.md) |
| 0.44 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.44 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.44 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.44 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.44 | 1 | [NavigationMenuTrigger](../huntabyte-bits-ui/bits-ui-navigationmenutrigger.md) |
| 0.45 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.45 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.45 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.45 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.45 | 1 | [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) |
| 0.45 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.45 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.46 | 1 | [NzResult](ng-zorro-antd-nzresult.md) |
| 0.46 | 1 | [NzTdAddOn](ng-zorro-antd-nztdaddon.md) |
| 0.46 | 1 | [NzInputNumber](ng-zorro-antd-nzinputnumber.md) |
| 0.46 | 2 | [OneSlidePerMove](../leboncoin-spark-web/spark-oneslidepermove.md), [TwoSlidesPerPage](../leboncoin-spark-web/spark-twoslidesperpage.md) |
| 0.46 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.46 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.46 | 1 | [Banner](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.46 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |
| 0.46 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.46 | 1 | [ScrollAreaDemoCustom](../huntabyte-bits-ui/docs-scrollareademocustom.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/input/input-wrapper.component.ts`
- Read on 2026-12-02
- Fingerprint `826053492976`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
