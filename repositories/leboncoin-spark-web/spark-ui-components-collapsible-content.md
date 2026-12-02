---
component: leboncoin/spark-web#packages/components/src/collapsible/Content.tsx:Collapsible.Content
name: Collapsible.Content
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 84.5
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.6875
  i18n: 1
  performance: 0.697
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - usage-examples
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/collapsible/Trigger.tsx:Collapsible.Trigger
  - leboncoin/spark-web#packages/components/src/link-box/LinkBoxLink.tsx:LinkBox.Link
  - leboncoin/spark-web#packages/components/src/tag/Tag.tsx:Tag
  - leboncoin/spark-web#packages/components/src/radio-group/RadioLabel.tsx:RadioLabel
  - leboncoin/spark-web#packages/components/src/switch/SwitchLabel.tsx:SwitchLabel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5e4eab1e11cf
---

# Collapsible.Content

[← all components](../../README.md) · 84.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Collapsible.Content
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Collapsible.Content"]{1.000, 0.800, 0.688, 0.740, 0.697, 0.947, 0.635, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Collapsible.Panel  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Collapsible.Panel | `@base-ui/react/collapsible` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yCollapsible](spark-a11ycollapsible.md) | 57.4 |
| [CollapsibleDemo](../huntabyte-bits-ui/docs-collapsibledemo.md) | 57.7 |
| [CollapsibleDemoTransitions](../huntabyte-bits-ui/docs-collapsibledemotransitions.md) | 57.7 |
| [CollapsibleHiddenUntilFoundDemo](../huntabyte-bits-ui/docs-collapsiblehiddenuntilfounddemo.md) | 57.7 |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md) | 58.2 |
| [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) | 60.4 |
| [CollapsibleMountAnimationTest](../sveltejs-kit/tests-collapsiblemountanimationtest.md) | 67.2 |
| [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) | 69.9 |
| [CollapsibleForceMountTest](../sveltejs-kit/tests-collapsibleforcemounttest.md) | 72.4 |
| [CollapsibleHiddenUntilFoundTest](../sveltejs-kit/tests-collapsiblehiddenuntilfoundtest.md) | 72.4 |
| [CollapsibleTest](../sveltejs-kit/tests-collapsibletest.md) | 72.4 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Collapsible.Trigger](spark-ui-components-collapsible-trigger.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Collapsible.Content
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Collapsible.Content +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    LinkBox.Link: [0.82, 0.20]
    Tag: [0.51, 0.12]
    RadioLabel +1 tied: [0.46, 0.15]
    Avatar.Image: [0.43, 0.36]
    CheckboxLabel: [0.16, 0.10]
    Menu.Separator: [0.11, 0.19]
    Card.Content: [0.08, 0.36]
    Avatar.User: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Collapsible.Trigger](spark-ui-components-collapsible-trigger.md) |
| 0.03 | 1 | [LinkBox.Link](spark-ui-components-linkbox-link.md) |
| 0.07 | 1 | [Tag](spark-ui-components-tag.md) |
| 0.08 | 2 | [RadioLabel](spark-ui-components-radiolabel.md), [SwitchLabel](spark-ui-components-switchlabel.md) |
| 0.08 | 1 | [Avatar.Image](spark-ui-components-avatar-image.md) |
| 0.12 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.13 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.13 | 1 | [Card.Content](spark-ui-components-card-content.md) |
| 0.13 | 1 | [Avatar.User](spark-ui-components-avatar-user.md) |
| 0.13 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.14 | 5 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md), [Dialog.Portal](spark-ui-components-dialog-portal.md), [Drawer.Portal](spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](spark-ui-components-inputgroup-trailingicon.md) |
| 0.14 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.15 | 1 | [Progress.Track](spark-ui-components-progress-track.md) |
| 0.15 | 1 | [Root](spark-ui-components-root.md) |
| 0.15 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.15 | 1 | [TextLink](spark-ui-components-textlink.md) |
| 0.15 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.15 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.15 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.15 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.15 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.15 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.15 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.15 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.15 | 1 | [NzGraphDefs](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphdefs.md) |
| 0.16 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/collapsible/Content.tsx`
- Read on 2026-12-02
- Fingerprint `5e4eab1e11cf`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
