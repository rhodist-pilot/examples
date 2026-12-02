---
component: NG-ZORRO/ng-zorro-antd#components/upload/upload-list.component.ts:NzUploadList
name: NzUploadList
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 71.46
dimensions:
  accessibility: 0.8889
  api-design: 0.9167
  code-quality: 0.835
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.4551
  resilience: 0.45
  security: 0.8696
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 21
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - import-hygiene
  - input-defaults
  - input-documentation
  - link-name
  - loading-state-handling
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter.component.ts:NzTableFilter
  - leboncoin/spark-web#documentation/helpers/ComponentDecisionTree/ComponentDecisionGuide.tsx:ComponentDecisionGuide
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list-content.component.ts:NzCheckListContent
  - tailwindlabs/headlessui#playgrounds/vue/src/components/dialog/slide-over.vue:SlideOver
  - codesandbox/sandpack#dist/index.mjs:SandpackPreview
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9fb2546a6349
---

# NzUploadList

[← all components](../../README.md) · 71.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzUploadList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzUploadList"]{0.889, 1.000, 0.917, 0.000, 0.600, 0.455, 0.835, 1.000, 0.800, 0.450, 0.375, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 89% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 2 of 5 | 46%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 84% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 45%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: listType, locale, items, icons, onPreview, onRemove, onDownload, previewFile, previewIsImage, iconRender. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 137904 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |
| Compressed bundle size | Performance | 42% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 22032 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 11 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Link names | Accessibility | 67% | Every link has a name assistive technology can announce. | Give every link a name assistive technology can announce, one that says where it goes: visible text, a labeling attribute, or a labeling relationship. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/upload/upload-list.component.ts:133` | `unicorn/prefer-string-starts-ends-with` | error | Prefer String#startsWith over a regex with a caret. |
| `components/upload/upload-list.component.ts:135` | `unicorn/prefer-string-starts-ends-with` | error | Prefer String#startsWith over a regex with a caret. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

26 elements, nested 6 deep: 6 interactive, 20 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-upload-list
└─ div
   └─ div
      ├─ div             when file.iconType is 'uploading'
      ├─ a               when file.iconType is not 'uploading' and file.iconType is 'thumbnail'
      │  └─ img          when file.isImageUrl is true
      ├─ div             when file.iconType is not 'uploading' and file.iconType is not 'thumbnail'
      ├─ nz-icon         when file.isUploading is true
      ├─ nz-icon         when file.isUploading is false
      ├─ nz-icon         when file.isUploading is false
      ├─ nz-icon         when _listType is not 'picture' and _listType is not 'picture-card'
      ├─ button          when file.showRemove is true
      │  └─ nz-icon      when icons.removeIcon is false
      ├─ button          when file.showDownload is true
      │  └─ nz-icon      when icons.downloadIcon is false
      ├─ span            when _listType is not 'picture-card'
      ├─ span            when icons.extra is true
      ├─ a               text from prop  ·  when file.url is true
      ├─ span            text from prop  ·  when file.url is false
      ├─ div
      │  └─ span
      ├─ span            when _listType is 'picture-card'
      │  └─ a            when file.showPreview is true
      │     └─ nz-icon   when icons.previewIcon is false
      └─ div             when file.isUploading is true
         └─ nz-progress
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-upload-list** — Rhodist could not tell what kind of element \<nz-upload-list> is.
- (!) **a** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-progress** — Rhodist could not tell what kind of element \<nz-progress> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzUploadList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzUploadList: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableFilter: [0.82, 0.42]
    ComponentDecisionGuide: [0.80, 0.10]
    NzCheckListContent: [0.60, 0.49]
    SlideOver: [0.13, 0.41]
    SandpackPreview · codesandbox/sandpack-react +1 tied: [0.11, 0.14]
    NzCronExpressionPreview: [0.09, 0.43]
    ComponentGuide: [0.09, 0.13]
    ThemeEditor: [0.08, 0.26]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.41 | 1 | [ComponentDecisionGuide](../leboncoin-spark-web/spark-componentdecisionguide.md) |
| 0.43 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.46 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.46 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.47 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.47 | 1 | [ComponentGuide](../leboncoin-spark-web/spark-componentguide.md) |
| 0.47 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.47 | 1 | [App](ng-zorro-antd-app.md) |
| 0.47 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.47 | 1 | [ComponentMeta](ng-zorro-antd-componentmeta.md) |
| 0.47 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.48 | 1 | [AccordionMultiHiddenUntilFoundTest](../sveltejs-kit/tests-accordionmultihiddenuntilfoundtest.md) |
| 0.48 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.48 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.48 | 1 | [AccordionHiddenUntilFoundTest](../sveltejs-kit/tests-accordionhiddenuntilfoundtest.md) |
| 0.48 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.48 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.48 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.49 | 1 | [SidebarNavItems](../huntabyte-bits-ui/docs-sidebarnavitems.md) |
| 0.49 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.49 | 1 | [NzHashCode](ng-zorro-antd-nzhashcode.md) |
| 0.49 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.49 | 1 | [TabsTest](../sveltejs-kit/tests-tabstest.md) |
| 0.49 | 1 | [SidebarNavMainItems](../huntabyte-bits-ui/docs-sidebarnavmainitems.md) |
| 0.49 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.49 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.49 | 2 | [AlertDialogForceMountTest](../sveltejs-kit/tests-alertdialogforcemounttest.md), [DialogForceMountTest](../sveltejs-kit/tests-dialogforcemounttest.md) |
| 0.49 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.49 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.49 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.49 | 1 | [DialogTest](../sveltejs-kit/tests-dialogtest.md) |
| 0.49 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.50 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.50 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/upload/upload-list.component.ts`
- Read on 2026-12-02
- Fingerprint `9fb2546a6349`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
