---
name: Anchor
repository: rhodist-pilot/ant-design
source: components/anchor/Anchor.tsx
framework: React
written or installed: written
owner: none
score: 72.95
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - translatable text
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Anchor

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Anchor
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Anchor"]{1.0000, 0.6125, 0.7599, 0.6462, 0.5000, 0.7311, 1.0000, 0.5334, 0.1842, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 89.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 312.4 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 19 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 44 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 368 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Anchor.tsx:402`: React Hook useEffect has a missing dependency: 'setCurrentActiveLink'
  - `Anchor.tsx:407`: React Hook useEffect has a missing dependency: 'updateInk'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, rootClassName, style. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Affix"] --> c["Anchor"]
  p1["AnchorContext.Provider"] --> c
  p2["AnchorLink"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Anchor
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Anchor: [0.93, 0.50] radius: 8, color: #1a7f37
    DateRangeFieldDemo: [0.52, 0.28]
    DateRangePickerDemo: [0.52, 0.27]
    Folder: [0.52, 0.36]
    NzSplitter: [0.52, 0.47]
    ScrollAreaCorner: [0.52, 0.79]
    SelectArrow: [0.52, 0.69]
    Skeleton.Line: [0.52, 0.53]
    Splitter: [0.52, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in DateRangeFieldDemo: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in DateRangePickerDemo: what it is for and what it is made of. |
| [Folder](../ant-design-x/ant-design-x-folder.md) | @ant-design/x | React | 64.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in Folder: what it is for and what it is made of. |
| [NzSplitter](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsplitter.md) | ng-zorro-antd | Angular | 71.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in NzSplitter: what it is for and what it is made of. |
| [ScrollAreaCorner](../mui-base-ui/base-ui-react-scrollareacorner.md) | @base-ui/react | React | 90.1 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in ScrollAreaCorner: what it is for and what it is made of. |
| [SelectArrow](../mui-base-ui/base-ui-react-selectarrow.md) | @base-ui/react | React | 84.6 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in SelectArrow: what it is for and what it is made of. |
| [Skeleton.Line](../rhodist-pilot-spark-web/spark-ui-components-skeleton-line.md) | @spark-ui/components | React | 74.9 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in Skeleton.Line: what it is for and what it is made of. |
| [Splitter](antd-splitter.md) | antd | React | 82.8 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in Splitter: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
