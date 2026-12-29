---
name: RefAutoComplete
repository: rhodist-pilot/ant-design
source: components/auto-complete/AutoComplete.tsx
framework: React
written or installed: written
owner: none
score: 77.49
findings:
  - component description
  - deprecation hygiene
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RefAutoComplete

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RefAutoComplete
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["RefAutoComplete"]{1.0000, 1.0000, 0.6250, 0.2143, 0.8308, 0.5000, 0.8875, 1.0000, 0.8000, 0.0862, 1.0000, 0.9667, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 24 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: dataSource, status, popupClassName, dropdownClassName, dropdownMatchSelectWidth, popupMatchSelectWidth, classNames, styles, dropdownRender, popupRender, dropdownStyle, onDropdownVisibleChange, onOpenChange, showSearch, rootClassName, prefix, suffix, suffixIcon, size, disabled, bordered, showArrow, variant, loadingIcon, prefixCls, className, style, children, allowClear. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 153.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 637.0 KB of code from outside its repository, mostly from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 22.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 29 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: dropdownRender (slot), popupRender (slot), prefix (slot), suffixIcon (slot), loadingIcon (slot). Rename them to match. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `AutoComplete.tsx:238`: React Hook useMemo has a missing dependency: 'customizeInput'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: showArrow. Mark each one as deprecated and name its replacement. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Select"] --> c["RefAutoComplete"]
```

## Similarity

```mermaid
quadrantChart
    title RefAutoComplete
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RefAutoComplete: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.27, 0.25]
    AccordionContent: [0.27, 0.34]
    AccordionItem: [0.27, 0.35]
    AlertDialogContent: [0.27, 0.27]
    AlertDialogOverlay: [0.27, 0.43]
    AnchorAdapter: [0.27, 0.41]
    AnimatedNavigationItem: [0.27, 0.46]
    AnimatedNavigationItemLayout: [0.27, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogContent](../rhodist-pilot-bits-ui/bits-ui-alertdialogcontent.md) | bits-ui | Svelte | 63.6 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogOverlay](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnchorAdapter](../rhodist-pilot-naive-ui/naive-ui-anchoradapter.md) | naive-ui | Vue | 72.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItem](../compose-material3/material3-animatednavigationitem.md) | material3 | Jetpack Compose | 75.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItemLayout](../compose-material3/material3-animatednavigationitemlayout.md) | material3 | Jetpack Compose | 65.4 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
