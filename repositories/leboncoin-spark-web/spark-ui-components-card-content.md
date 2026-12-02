---
component: leboncoin/spark-web#packages/components/src/card/Content.tsx:Card.Content
name: Card.Content
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 82.02
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 1
  performance: 0.697
  resilience: 0.5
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
  - input-defaults
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/avatar/AvatarUser.tsx:Avatar.User
  - leboncoin/spark-web#packages/components/src/text-link/TextLink.tsx:TextLink
  - leboncoin/spark-web#packages/components/src/collapsible/Content.tsx:Collapsible.Content
  - leboncoin/spark-web#packages/components/src/collapsible/Trigger.tsx:Collapsible.Trigger
  - leboncoin/spark-web#packages/components/src/link-box/LinkBoxLink.tsx:LinkBox.Link
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 106dd53cd405
---

# Card.Content

[← all components](../../README.md) · 82.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Card.Content
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Card.Content"]{1.000, 0.667, 0.813, 0.740, 0.697, 1.000, 0.635, 1.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Component    text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ComponentDecisionGuide](spark-componentdecisionguide.md) | 53.3 |
| [A11yCard](spark-a11ycard.md) | 59.7 |

## How it compares

```mermaid
quadrantChart
    title Card.Content
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Card.Content: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar.User: [0.82, 0.57]
    TextLink: [0.56, 0.69]
    Collapsible.Content +1 tied: [0.23, 0.64]
    LinkBox.Link: [0.20, 0.35]
    RadioLabel +1 tied: [0.15, 0.30]
    Menu.Group +3 tied: [0.15, 0.48]
    Typography.Link: [0.12, 0.10]
    Tag: [0.08, 0.27]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 1 | [Avatar.User](spark-ui-components-avatar-user.md) |
| 0.09 | 1 | [TextLink](spark-ui-components-textlink.md) |
| 0.13 | 2 | [Collapsible.Content](spark-ui-components-collapsible-content.md), [Collapsible.Trigger](spark-ui-components-collapsible-trigger.md) |
| 0.14 | 1 | [LinkBox.Link](spark-ui-components-linkbox-link.md) |
| 0.14 | 2 | [RadioLabel](spark-ui-components-radiolabel.md), [SwitchLabel](spark-ui-components-switchlabel.md) |
| 0.14 | 4 | [Menu.Group](spark-ui-components-menu-group.md), [Menu.Portal](spark-ui-components-menu-portal.md), [Menu.Positioner](spark-ui-components-menu-positioner.md), [Menu.RadioGroup](spark-ui-components-menu-radiogroup.md) |
| 0.15 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.15 | 1 | [Tag](spark-ui-components-tag.md) |
| 0.16 | 1 | [Avatar.Image](spark-ui-components-avatar-image.md) |
| 0.16 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.17 | 1 | [Card](spark-ui-components-card.md) |
| 0.18 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.18 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](spark-ui-components-ratingdisplayprovider.md) |
| 0.19 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.19 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.20 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.20 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.20 | 1 | [Item](../framer-motion/framer-motion-item.md) |
| 0.20 | 1 | [Root](spark-ui-components-root.md) |
| 0.20 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.20 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.20 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.20 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.20 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.20 | 1 | [Typography.Title](../ant-design-ant-design/antd-typography-title.md) |
| 0.20 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.20 | 1 | [Progress.Track](spark-ui-components-progress-track.md) |
| 0.21 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.21 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.21 | 1 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/card/Content.tsx`
- Read on 2026-12-02
- Fingerprint `106dd53cd405`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
