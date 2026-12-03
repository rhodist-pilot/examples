---
component: react-component/select#es/BaseSelect/index.js:BaseSelect
name: BaseSelect
repository: react-component/select
origin: installed
owner: null
ownerSource: null
version: 1.12.1
score: 58.65
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.7186
  composition: 0.375
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.5238
  resilience: 0.7421
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - required-input-defaults
  - simple-functions
  - ssr-compatibility
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/select#es/SelectInput/Input.js:Input
  - react-component/input#es/Input.js:Input
  - react-component/cascader#es/Cascader.js:Cascader
  - mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
  - mui/base-ui#slider/root/SliderRoot.mjs:SliderRoot
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 4f57c26adf95
---

# BaseSelect

[← all components](../../README.md) · 58.6 · react · react-component/select

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title BaseSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["BaseSelect"]{1.000, 0.500, 0.214, 0.000, 0.524, 0.719, 1.000, 1.000, 0.742, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 50%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 52%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 72% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 74% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 56 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, prefixCls, className, styles, classNames, showSearch, tagRender, showScrollBar, direction, omitDomProps, displayValues, onDisplayValuesChange, emptyOptions, notFoundContent, onClear, maxCount, placeholder, mode, disabled, loading, getInputElement, getRawInputElement, open, defaultOpen, onPopupVisibleChange, activeValue, onActiveValueChange, activeDescendantId, searchValue, autoClearSearchValue, onSearch, onSearchSplit, tokenSeparators, allowClear, prefix, suffix, suffixIcon, clearIcon, OptionList, animation, transitionName, popupStyle, popupClassName, popupMatchSelectWidth, popupRender, popupAlign, placement, builtinPlacements, getPopupContainer, showAction, onFocus, onBlur, onKeyUp, onKeyDown, onMouseDown, components. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 76 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, prefixCls, className, styles, classNames, showSearch, tagRender, showScrollBar, direction, omitDomProps, displayValues, onDisplayValuesChange, emptyOptions, notFoundContent, onClear, maxCount, placeholder, mode, disabled, loading, getInputElement, getRawInputElement, open, defaultOpen, onPopupVisibleChange, activeValue, onActiveValueChange, activeDescendantId, searchValue, autoClearSearchValue, onSearch, onSearchSplit, tokenSeparators, allowClear, prefix, suffix, suffixIcon, clearIcon, OptionList, animation, transitionName, popupStyle, popupClassName, popupMatchSelectWidth, popupRender, popupAlign, placement, builtinPlacements, getPopupContainer, showAction, onFocus, onBlur, onKeyUp, onKeyDown, onMouseDown, components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 23% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'id', 'prefixCls', 'className', 'styles', 'classNames', 'showSearch', 'tagRender', 'direction', 'omitDomProps', 'displayValues', 'onDisplayValuesChange', 'emptyOptions', 'maxCount', 'placeholder', 'mode', 'loading', 'getInputElement', 'getRawInputElement', 'open', 'onPopupVisibleChange', 'activeValue', 'activeDescendantId', 'searchValue', 'autoClearSearchValue', 'onSearch', 'allowClear', 'prefix', 'suffixIcon', 'clearIcon', 'OptionList', 'animation', 'transitionName', 'popupStyle', 'popupClassName', 'popupMatchSelectWidth', 'popupRender', 'popupAlign', 'placement', 'builtinPlacements', 'getPopupContainer', 'components', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 8 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Dependency weight | Performance | 35% | The component delivers 183.7 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

8 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/BaseSelect/index.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/BaseSelect/index.js:33` | `no-unused-vars` | error | Variable 'tagRender' is declared but never used. Unused variables should start with a '_'. |
| `es/BaseSelect/index.js:36` | `no-unused-vars` | error | Variable 'omitDomProps' is declared but never used. Unused variables should start with a '_'. |
| `es/BaseSelect/index.js:60` | `no-unused-vars` | error | Variable 'activeDescendantId' is declared but never used. Unused variables should start with a '_'. |
| `es/BaseSelect/index.js:63` | `no-unused-vars` | error | Variable 'autoClearSearchValue' is declared but never used. Unused variables should start with a '_'. |
| `es/BaseSelect/index.js:206` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'mode', 'multiple', and 'onInternalSearch' |
| `es/BaseSelect/index.js:216` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'triggerOpen' |
| `es/BaseSelect/index.js:382` | `no-extra-boolean-cast` | error | Redundant double negation |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BaseSelectContext.Provider  text from prop
└─ Polite
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BaseSelectContext.Provider | `../hooks/useBaseProps` | _not audited_ |
| Polite | `./Polite` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TypedSelect](rc-component-select-typedselect.md) | 59.5 |
| [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) | 62.0 |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | 66.5 |

## How it compares

```mermaid
quadrantChart
    title BaseSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BaseSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    Input · rc-component/select: [0.82, 0.56]
    Input · rc-component/input: [0.51, 0.90]
    Cascader: [0.39, 0.86]
    AccordionRoot: [0.38, 0.88]
    SliderRoot: [0.36, 0.75]
    Toggle: [0.30, 0.71]
    SliderThumb: [0.23, 0.63]
    ToggleGroup: [0.08, 0.67]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.46 | 1 | [Input · @rc-component/select](rc-component-select-input.md) |
| 0.47 | 1 | [Input · @rc-component/input](../react-component-input/rc-component-input-input.md) |
| 0.47 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.47 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.47 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.48 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.48 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.48 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.48 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.49 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.49 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.49 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.49 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.49 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.50 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.50 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.50 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.50 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.50 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.50 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.50 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.50 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.50 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.51 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.51 | 1 | [TextArea](../react-component-input/rc-component-input-textarea.md) |
| 0.51 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.51 | 1 | [Rate](../react-component-rate/rc-component-rate-rate.md) |
| 0.51 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.51 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.51 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.51 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.51 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.51 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.51 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.51 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.51 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.51 | 1 | [RefSelectTrigger](rc-component-select-refselecttrigger.md) |
| 0.51 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.52 | 1 | [Slider](../react-component-slider/rc-component-slider-slider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/BaseSelect/index.js`
- Read on 2026-12-02
- Fingerprint `4f57c26adf95`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
