---
component: leboncoin/spark-web#packages/components/src/menu/MenuPositioner.tsx:Menu.Positioner
name: Menu.Positioner
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.13
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9167
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.75
  i18n: 1
  performance: 0.1667
  resilience: null
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 10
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
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/menu/MenuGroup.tsx:Menu.Group
  - leboncoin/spark-web#packages/components/src/menu/MenuPortal.tsx:Menu.Portal
  - leboncoin/spark-web#packages/components/src/menu/MenuRadioGroup.tsx:Menu.RadioGroup
  - ant-design/ant-design#components/typography/Paragraph.tsx:Typography.Paragraph
  - ant-design/ant-design#components/typography/Link.tsx:Typography.Link
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 0674a3fb3987
---

# Menu.Positioner

[← all components](../../README.md) · 77.1 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Menu.Positioner
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Menu.Positioner"]{1.000, 0.500, 0.750, 0.740, 0.167, 0.917, 0.635, 1.000, 0.750, 1.000, 1.000}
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
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 3 · 1 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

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
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 12% | The component delivers 742.9 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
BaseMenu.Positioner  text from prop
└─ children          text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BaseMenu.Positioner | `@base-ui/react/menu` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yMenu](spark-a11ymenu.md) | 48.8 |

## Measures the same as

Rhodist measured this component as identical to 3 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Menu.Group](spark-ui-components-menu-group.md) | identical |
| [Menu.Portal](spark-ui-components-menu-portal.md) | identical |
| [Menu.RadioGroup](spark-ui-components-menu-radiogroup.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Menu.Positioner
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Menu.Positioner +3 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Typography.Paragraph: [0.82, 0.77]
    Typography.Link: [0.69, 0.38]
    AntdProvider +1 tied: [0.38, 0.10]
    Combobox.Portal +2 tied: [0.23, 0.17]
    PurePanel: [0.16, 0.51]
    Menu.Separator: [0.13, 0.44]
    Avatar.User: [0.11, 0.67]
    Typography.Text: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 3 | [Menu.Group](spark-ui-components-menu-group.md), [Menu.Portal](spark-ui-components-menu-portal.md), [Menu.RadioGroup](spark-ui-components-menu-radiogroup.md) |
| 0.08 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.09 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.11 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](spark-ui-components-ratingdisplayprovider.md) |
| 0.12 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.13 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.13 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.13 | 1 | [Avatar.User](spark-ui-components-avatar-user.md) |
| 0.14 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.14 | 1 | [Item](../framer-motion/framer-motion-item.md) |
| 0.14 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.14 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.14 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.14 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.14 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.14 | 1 | [Typography.Title](../ant-design-ant-design/antd-typography-title.md) |
| 0.14 | 1 | [Progress.Track](spark-ui-components-progress-track.md) |
| 0.14 | 1 | [Card.Content](spark-ui-components-card-content.md) |
| 0.15 | 5 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md), [Dialog.Portal](spark-ui-components-dialog-portal.md), [Drawer.Portal](spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](spark-ui-components-inputgroup-trailingicon.md) |
| 0.15 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.15 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.15 | 1 | [TextLink](spark-ui-components-textlink.md) |
| 0.15 | 1 | [NzGraphDefs](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphdefs.md) |
| 0.15 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.15 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.15 | 4 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/menu/MenuPositioner.tsx`
- Read on 2026-12-02
- Fingerprint `0674a3fb3987`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
