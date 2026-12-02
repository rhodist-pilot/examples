---
component: NG-ZORRO/ng-zorro-antd#components/collapse/collapse-panel.component.ts:NzCollapsePanel
name: NzCollapsePanel
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 70.34
dimensions:
  accessibility: 0.5455
  api-design: 0.9048
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.7793
  resilience: 0.2143
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - button-name
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - loading-state-handling
  - null-tolerance
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/step/step.ts:WaStep
  - NG-ZORRO/ng-zorro-antd#components/page-header/page-header.component.ts:NzPageHeader
  - NG-ZORRO/ng-zorro-antd#components/layout/sider.component.ts:NzSider
  - NG-ZORRO/ng-zorro-antd#components/badge/ribbon.component.ts:NzRibbon
  - NG-ZORRO/ng-zorro-antd#components/form/form-control.component.ts:NzFormControl
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: abb4a80273b6
---

# NzCollapsePanel

[← all components](../../README.md) · 70.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCollapsePanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCollapsePanel"]{0.545, 1.000, 0.905, 0.000, 0.569, 0.779, 0.938, 1.000, 0.214, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 7 | 55%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 78% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 21%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzActive, nzShowArrow, nzExtra, nzHeader, nzExpandedIcon, nzCollapsible, onNzActiveChange. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing optional inputs | Resilience & Error Handling | 43% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 4 deep: 2 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-collapse-panel
├─ div               role="button"  ·  aria-expanded="(dynamic)"  ·  aria-disabled="(dynamic)"
│  ├─ div            when nzShowArrow is true  ·  role="button"
│  │  └─ nz-icon
│  ├─ span
│  └─ div            when nzExtra is true
└─ div
   └─ div
      └─ ng-content  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-collapse-panel** — Rhodist could not tell what kind of element \<nz-collapse-panel> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCollapsePanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCollapsePanel: [0.93, 0.50] radius: 8, color: #1a7f37
    WaStep: [0.82, 0.90]
    NzPageHeader: [0.51, 0.47]
    NzSider: [0.32, 0.37]
    NzRibbon: [0.30, 0.73]
    NzFormControl: [0.18, 0.41]
    NzFormLabel: [0.16, 0.30]
    SlideOver: [0.12, 0.40]
    NzAnchorLink: [0.08, 0.69]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [WaStep](../shoelace-style-webawesome/awesome-me-webawesome-wastep.md) |
| 0.37 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.39 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.39 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.40 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.41 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.41 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.41 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.41 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.42 | 1 | [App](ng-zorro-antd-app.md) |
| 0.42 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.42 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.42 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.42 | 1 | [NzSegmentedItem](ng-zorro-antd-nzsegmenteditem.md) |
| 0.42 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.43 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.43 | 1 | [WaTab](../shoelace-style-webawesome/awesome-me-webawesome-watab.md) |
| 0.43 | 1 | [FileUpload.Dropzone](../leboncoin-spark-web/spark-ui-components-fileupload-dropzone.md) |
| 0.43 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.43 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.43 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.43 | 1 | [AjaxUploader](../react-component-upload/rc-component-upload-ajaxuploader.md) |
| 0.43 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.43 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.44 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.44 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.44 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.44 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |
| 0.44 | 1 | [WaPopup](../shoelace-style-webawesome/awesome-me-webawesome-wapopup.md) |
| 0.44 | 1 | [NavigationMenuTrigger](../radix-ui-primitives/radix-ui-react-navigation-menu-navigationmenutrigger.md) |
| 0.44 | 1 | [Radio](../ant-design-ant-design/antd-radio.md) |
| 0.44 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.44 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.44 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.44 | 1 | [Banner](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.44 | 3 | [DateHeader](ng-zorro-antd-dateheader.md), [DecadeHeader](ng-zorro-antd-decadeheader.md), [MonthHeader](ng-zorro-antd-monthheader.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/collapse/collapse-panel.component.ts`
- Read on 2026-12-02
- Fingerprint `abb4a80273b6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
