---
name: ConfigProvider
repository: rhodist-pilot/ant-design
source: components/config-provider/index.tsx
framework: React
written or installed: written
owner: none
score: 74.23
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - style overrides
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ConfigProvider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfigProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ConfigProvider"]{1.0000, 0.5714, 0.6115, 0.8800, 0.5000, 0.5539, 1.0000, 0.0825, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 89 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 56696 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 295.2 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9936 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 43. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 706 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `index.tsx:483`: React Hook useCallback has missing dependencies: 'props', and 'parentContext'
  - `index.tsx:502`: Cannot reassign variables declared outside of the component/hook
  - `index.tsx:634`: React Hook useMemo was passed a dependency list that is not an array literal. This means we can't statically verify whether you've passed the correct dependencies.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 97 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: getTargetContainer, getPopupContainer, prefixCls, iconPrefixCls, children, renderEmpty, csp, autoInsertSpaceInButton, variant, form, input, inputPassword, inputSearch, otp, inputNumber, textArea, autoComplete, select, pagination, locale, componentSize, componentDisabled, direction, space, splitter, virtual, dropdownMatchSelectWidth, popupMatchSelectWidth, popupOverflow, theme, warning, alert, affix, anchor, app, button, calendar, carousel, cascader, treeSelect, collapse, divider, drawer, typography, skeleton, spin, segmented, statistic, steps, image, layout, list, listy, mentions, modal, progress, result, slider, masonry, breadcrumb, menu, floatButton, floatButtonGroup, checkbox, descriptions, empty, badge, borderBeam, radio, rate, ribbon, switch, transfer, avatar, message, tag, table, card, cardMeta, tabs, timeline, timePicker, upload, notification, tree, colorPicker, datePicker, rangePicker, dropdown, flex, tour, tooltip, popover, popconfirm, watermark, qrcode. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ConfigContext.Provider"] --> c["ConfigProvider"]
  p1["DesignTokenContext.Provider"] --> c
  p2["DisabledContextProvider"] --> c
  p3["IconContext.Provider"] --> c
  p4["IconStyle"] --> c
  p5["LocaleProvider"] --> c
  p6["MotionWrapper"] --> c
  p7["PropWarning"] --> c
  p8["ProviderChildren"] --> c
  p9["SizeContextProvider"] --> c
  p10["3 more"] --> c
  c --> u0["AntdProvider"]
  c --> u1["ConfirmDialogWrapper"]
```

**Components built on ConfigProvider**

- [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md)
- [ConfirmDialogWrapper](antd-confirmdialogwrapper.md)

## Similarity

```mermaid
quadrantChart
    title ConfigProvider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfigProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRadioGroup: [0.32, 0.17]
    Accordion: [0.32, 0.30]
    AccordionContent: [0.32, 0.39]
    AccordionDemoTransitions: [0.32, 0.16]
    AccordionItem: [0.32, 0.41]
    AccordionMountAnimationTest: [0.32, 0.46]
    AccordionMultiTest: [0.32, 0.49]
    AccordionSingleForceMountTest: [0.32, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yRadioGroup](../rhodist-pilot-spark-web/spark-a11yradiogroup.md) | spark | React | 54.6 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Accordion: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionContent: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoTransitions: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionItem: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
