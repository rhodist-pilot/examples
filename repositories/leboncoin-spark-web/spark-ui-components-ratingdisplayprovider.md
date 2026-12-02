---
component: leboncoin/spark-web#packages/components/src/rating-display/RatingDisplayContext.tsx:RatingDisplayProvider
name: RatingDisplayProvider
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 79.5
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 0.6354
  documentation: 0.75
  i18n: 1
  performance: 0.7436
  resilience: null
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - peer-dependency-correctness
  - small-dependency-tree
  - style-overrides
  - tree-shakability
  - visual-regression-baseline
similar:
  - ant-design/antd-style#es/factories/createThemeProvider/AntdProvider.js:AntdProvider
  - framer/motion#dist/es/components/Reorder/Item.mjs:Item
  - framer/motion#dist/es/components/Reorder/Group.mjs:Group
  - leboncoin/spark-web#packages/components/src/menu/MenuGroup.tsx:Menu.Group
  - leboncoin/spark-web#packages/components/src/menu/MenuPortal.tsx:Menu.Portal
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3e4fcc325ac3
---

# RatingDisplayProvider

[← all components](../../README.md) · 79.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RatingDisplayProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["RatingDisplayProvider"]{1.000, 0.500, 0.750, 0.700, 0.744, 1.000, 0.635, 1.000, 0.375, 1.000, 1.000}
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
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
RatingDisplayContext  text from prop
└─ children           text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RatingDisplayContext | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [RatingDisplay](spark-ui-components-ratingdisplay.md) | 83.4 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md) | identical |

## How it compares

```mermaid
quadrantChart
    title RatingDisplayProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RatingDisplayProvider +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Item: [0.82, 0.22]
    Group: [0.71, 0.24]
    Menu.Group +3 tied: [0.27, 0.54]
    Page · repo/ssr-testing: [0.13, 0.10]
    ThemeSwitcher: [0.13, 0.16]
    Page · repo/ssr-testing +1 tied: [0.10, 0.10]
    Page · repo/ssr-testing: [0.09, 0.10]
    Page · repo/ssr-testing +1 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md) |
| 0.08 | 1 | [Item](../framer-motion/framer-motion-item.md) |
| 0.08 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.11 | 4 | [Menu.Group](spark-ui-components-menu-group.md), [Menu.Portal](spark-ui-components-menu-portal.md), [Menu.Positioner](spark-ui-components-menu-positioner.md), [Menu.RadioGroup](spark-ui-components-menu-radiogroup.md) |
| 0.12 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.12 | 1 | [ThemeSwitcher](../ant-design-antd-style/antd-style-themeswitcher.md) |
| 0.12 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.12 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.12 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.12 | 8 | [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](spark-ui-components-select-leadingicon.md), [SelectGroupProvider](spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.13 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.13 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.13 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.13 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.13 | 3 | [TextareaGroup.LeadingIcon](spark-ui-components-textareagroup-leadingicon.md), [TextareaGroup.TrailingIcon](spark-ui-components-textareagroup-trailingicon.md), [Upload](../react-component-upload/rc-component-upload-upload.md) |
| 0.13 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |
| 0.13 | 4 | [CarouselImplementation](spark-carouselimplementation.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [ScrollingListImplementation](spark-scrollinglistimplementation.md) |
| 0.13 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.14 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/rating-display/RatingDisplayContext.tsx`
- Read on 2026-12-02
- Fingerprint `3e4fcc325ac3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
