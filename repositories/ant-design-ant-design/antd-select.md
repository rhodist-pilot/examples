---
component: ant-design/ant-design#components/select/index.tsx:Select
name: Select
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 75.43
dimensions:
  accessibility: null
  api-design: 0.8167
  code-quality: 0.7657
  composition: 0.75
  dependencies: 1
  documentation: 0.3125
  i18n: null
  performance: 0.5
  resilience: 0.1818
  security: 1
  testing: 0.8769
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - simple-functions
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/tree-select/index.tsx:TreeSelect
  - ant-design/ant-design#components/cascader/index.tsx:Cascader
  - ant-design/ant-design#components/typography/Base/index.tsx:Base
  - ant-design/ant-design#components/segmented/index.tsx:Segmented
  - ant-design/ant-design#components/auto-complete/AutoComplete.tsx:RefAutoComplete
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b999ebc79a79
---

# Select

[← all components](../../README.md) · 75.4 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Select
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Select"]{1.000, 0.817, 0.313, 0.877, 0.500, 0.766, 1.000, 0.182, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 82% |
| Documentation | 0.10 | 70% | 2 of 7 | 31%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 88% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 77% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 18%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: placement, mode, status, popupClassName, dropdownClassName, dropdownStyle, dropdownRender, onDropdownVisibleChange, dropdownMatchSelectWidth, popupMatchSelectWidth, onOpenChange. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 30 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 18% | Every optional input can be left out without breaking the component. | Add defensive access for the 9 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/select/index.tsx:269` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'props' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RcSelect
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RcSelect | `@rc-component/select` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ColorInput](antd-colorinput.md) | 57.0 |
| [RefAutoComplete](antd-refautocomplete.md) | 69.9 |

## How it compares

```mermaid
quadrantChart
    title Select
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Select: [0.93, 0.50] radius: 8, color: #1a7f37
    TreeSelect: [0.82, 0.47]
    Cascader: [0.38, 0.40]
    Base: [0.20, 0.10]
    Segmented: [0.16, 0.49]
    RefAutoComplete: [0.16, 0.38]
    NzGraphEdge: [0.10, 0.38]
    Form: [0.09, 0.51]
    Popover: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.34 | 1 | [Cascader](antd-cascader.md) |
| 0.37 | 1 | [Base](antd-base.md) |
| 0.38 | 1 | [Segmented](antd-segmented.md) |
| 0.38 | 1 | [RefAutoComplete](antd-refautocomplete.md) |
| 0.39 | 1 | [NzGraphEdge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphedge.md) |
| 0.39 | 1 | [Form](antd-form.md) |
| 0.39 | 1 | [Popover](antd-popover.md) |
| 0.39 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.39 | 1 | [NzSteps](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsteps.md) |
| 0.39 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.40 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.40 | 1 | [Listy](antd-listy.md) |
| 0.40 | 1 | [Tooltip · antd](antd-tooltip.md) |
| 0.40 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.40 | 1 | [AccordionItem](../radix-ui-primitives/radix-ui-react-accordion-accordionitem.md) |
| 0.40 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |
| 0.40 | 1 | [Collapse](antd-collapse.md) |
| 0.40 | 1 | [ConfigProvider](antd-configprovider.md) |
| 0.40 | 1 | [AccordionTrigger](../radix-ui-primitives/radix-ui-react-accordion-accordiontrigger.md) |
| 0.41 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.41 | 1 | [Slider](../radix-ui-primitives/radix-ui-react-slider-slider.md) |
| 0.41 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.41 | 1 | [Image](antd-image.md) |
| 0.41 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.41 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.41 | 1 | [Layout](antd-layout.md) |
| 0.41 | 1 | [Typography](antd-typography.md) |
| 0.41 | 1 | [NzFloatButtonGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.41 | 3 | [Layout.Content](antd-layout-content.md), [Layout.Footer](antd-layout-footer.md), [Layout.Header](antd-layout-header.md) |
| 0.41 | 1 | [NzDivider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdivider.md) |
| 0.41 | 1 | [SliderThumb](../radix-ui-primitives/radix-ui-react-slider-sliderthumb.md) |
| 0.41 | 1 | [NzCountdown](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) |
| 0.41 | 1 | [HookModal](antd-hookmodal.md) |
| 0.41 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.41 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.42 | 1 | [StatisticTimer](antd-statistictimer.md) |
| 0.42 | 1 | [Portal](../tailwindlabs-headlessui/headlessui-react-portal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/select/index.tsx`
- Read on 2026-12-02
- Fingerprint `b999ebc79a79`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
