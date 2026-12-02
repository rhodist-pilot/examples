---
component: leboncoin/spark-web#packages/components/src/textarea/TextareaGroup.tsx:TextareaGroup
name: TextareaGroup
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.21
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9474
  composition: 0.375
  dependencies: 0.6354
  documentation: 0.75
  i18n: null
  performance: 0.5382
  resilience: null
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - peer-dependency-correctness
  - small-bundle
  - small-dependency-tree
  - style-overrides
  - tree-shakability
  - visual-regression-baseline
similar:
  - ant-design/compatible#es/form/Form.js:Form
  - ant-design/ant-design#components/table/Table.tsx:Table
  - ant-design/ant-design#components/config-provider/index.tsx:ConfigProvider
  - umijs/dumi#dist/client/theme-api/DumiDemo/index.js:DumiDemo
  - leboncoin/spark-web#packages/components/src/link-box/LinkBox.tsx:LinkBox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3ccdd4c4943d
---

# TextareaGroup

[← all components](../../README.md) · 77.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextareaGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["TextareaGroup"]{1.000, 0.500, 0.750, 0.740, 0.538, 0.947, 0.635, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 75% |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 54%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Bundle size | Performance | 42% | The component's built code stays within the organization's budget for its category. | Raw bundle is 33239 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
InputGroup
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [InputGroup](spark-ui-components-inputgroup.md) | `../input` | 73.9 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yTextarea](spark-a11ytextarea.md) | 57.0 |

## How it compares

```mermaid
quadrantChart
    title TextareaGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextareaGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    Form: [0.82, 0.20]
    Table: [0.39, 0.60]
    ConfigProvider: [0.33, 0.42]
    DumiDemo: [0.10, 0.10]
    LinkBox: [0.09, 0.52]
    TextareaGroup.LeadingIcon +2 tied: [0.09, 0.44]
    CarouselImplementation +3 tied: [0.08, 0.19]
    AlertDialog: [0.08, 0.39]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [Form](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.15 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.16 | 1 | [ConfigProvider](../ant-design-ant-design/antd-configprovider.md) |
| 0.17 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.17 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.17 | 3 | [TextareaGroup.LeadingIcon](spark-ui-components-textareagroup-leadingicon.md), [TextareaGroup.TrailingIcon](spark-ui-components-textareagroup-trailingicon.md), [Upload](../react-component-upload/rc-component-upload-upload.md) |
| 0.18 | 4 | [CarouselImplementation](spark-carouselimplementation.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [ScrollingListImplementation](spark-scrollinglistimplementation.md) |
| 0.18 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.18 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.18 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.18 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.18 | 1 | [Root](spark-ui-components-root.md) |
| 0.18 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.18 | 1 | [GradientColorBar](../ant-design-ant-design/antd-gradientcolorbar.md) |
| 0.18 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.18 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.18 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.18 | 1 | [Form.Provider](../ant-design-ant-design/antd-form-provider.md) |
| 0.19 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.19 | 1 | [RefForm](../react-component-field-form/rc-component-form-refform.md) |
| 0.19 | 11 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 5 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/textarea/TextareaGroup.tsx`
- Read on 2026-12-02
- Fingerprint `3ccdd4c4943d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
