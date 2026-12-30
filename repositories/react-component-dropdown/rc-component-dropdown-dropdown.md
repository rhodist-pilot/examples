---
name: Dropdown
repository: react-component/dropdown
source: es/Dropdown.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, hualei5280@gmail.com
score: 71.9
findings:
  - component description
  - controlled uncontrolled support
  - empty state handling
  - error containment
  - few inputs
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - tree shakability
very similar components: none
component version: 2.0.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Dropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Dropdown"]{1.0000, 0.7125, 0.0000, 0.6667, 0.9750, 1.0000, 0.8000, 0.1739, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: minOverlayWidthMatchTrigger, arrow, onOpenChange, onOverlayClick, prefixCls, transitionName, overlayClassName, openClassName, animation, align, overlayStyle, placement, placements, overlay, trigger, alignPoint, showAction, hideAction, open, autoFocus, getPopupContainer, children, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 15 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 167.4 KB of code from outside its repository, mostly from @rc-component/trigger, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Dropdown.js:1`: '\_extends' is a function.
  - `Dropdown.js:29`: Variable 'disabled' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["Trigger"] --> c["Dropdown"]
```

## Similarity

```mermaid
quadrantChart
    title Dropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown · rc-component/dropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarFallback: [0.57, 0.31]
    CheckboxGroupLabel: [0.57, 0.31]
    Circle: [0.57, 0.54]
    DateFieldSegment: [0.57, 0.37]
    DateRangeFieldLabel: [0.57, 0.31]
    Dropdown · antd: [0.57, 0.57]
    Dropdown.Button: [0.57, 0.48]
    EllipsisTooltip: [0.57, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarFallback](../rhodist-pilot-bits-ui/bits-ui-avatarfallback.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [CheckboxGroupLabel](../rhodist-pilot-bits-ui/bits-ui-checkboxgrouplabel.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Circle](../rhodist-pilot-ant-design/antd-circle.md) | antd | React | 74.5 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [DateFieldSegment](../rhodist-pilot-bits-ui/bits-ui-datefieldsegment.md) | bits-ui | Svelte | 64.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [DateRangeFieldLabel](../rhodist-pilot-bits-ui/bits-ui-daterangefieldlabel.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Dropdown · antd](../rhodist-pilot-ant-design/antd-dropdown.md) | antd | React | 76.0 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Dropdown.Button](../rhodist-pilot-ant-design/antd-dropdown-button.md) | antd | React | 70.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [EllipsisTooltip](../rhodist-pilot-ant-design/antd-ellipsistooltip.md) | antd | React | 66.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
