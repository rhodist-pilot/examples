---
component: leboncoin/spark-web#packages/components/src/menu/MenuLinkItem.tsx:Menu.LinkItem
name: Menu.LinkItem
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 84.67
dimensions:
  accessibility: 1
  api-design: 0.8333
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 1
  i18n: 1
  performance: 0.697
  resilience: 0
  security: 0.8696
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - validated-urls
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer-item.component.ts:FooterItem
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor-link.component.ts:NzAnchorLink
  - tusen-ai/naive-ui#src/log/src/LogLoader.tsx:LogLoader
  - tusen-ai/naive-ui#src/upload/src/UploadFile.tsx:UploadFile
  - NG-ZORRO/ng-zorro-antd#components/badge/ribbon.component.ts:NzRibbon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 99acb03e5119
---

# Menu.LinkItem

[← all components](../../README.md) · 84.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Menu.LinkItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Menu.LinkItem"]{1.000, 1.000, 0.833, 1.000, 0.800, 0.697, 0.947, 0.635, 1.000, 0.000, 0.750, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
MenuItem
└─ a
   ├─ Icon
   │  └─ Link
   └─ span         text from prop
      └─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |
| Link | `@spark-ui/icons/Link` | _not audited_ |
| MenuItem | `./MenuItem` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yMenu](spark-a11ymenu.md) | 50.8 |

## How it compares

```mermaid
quadrantChart
    title Menu.LinkItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Menu.LinkItem: [0.93, 0.50] radius: 8, color: #1a7f37
    FooterItem: [0.82, 0.26]
    NzAnchorLink: [0.51, 0.38]
    LogLoader: [0.14, 0.15]
    UploadFile: [0.11, 0.10]
    NzRibbon: [0.11, 0.40]
    Switch: [0.10, 0.19]
    Popover.Anchor +1 tied: [0.10, 0.39]
    Typography.Paragraph: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.24 | 1 | [NzAnchorLink](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) |
| 0.28 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.28 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.28 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.28 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.28 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.29 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.29 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.29 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.29 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.29 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.29 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.29 | 1 | [Link](../tusen-ai-naive-ui/naive-ui-link.md) |
| 0.29 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.29 | 1 | [NzStatisticContentValue](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.29 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.29 | 1 | [Card](spark-documentation-helpers-card-index-card.md) |
| 0.30 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.30 | 4 | [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md), [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md), [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md), [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) |
| 0.30 | 4 | [Menu.Group](spark-ui-components-menu-group.md), [Menu.Portal](spark-ui-components-menu-portal.md), [Menu.Positioner](spark-ui-components-menu-positioner.md), [Menu.RadioGroup](spark-ui-components-menu-radiogroup.md) |
| 0.30 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.30 | 1 | [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) |
| 0.30 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.30 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.30 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.30 | 1 | [GithubButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-githubbutton.md) |
| 0.30 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.30 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/menu/MenuLinkItem.tsx`
- Read on 2026-12-02
- Fingerprint `99acb03e5119`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
