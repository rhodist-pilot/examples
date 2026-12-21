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
rhodist version: source-42e1f44fabbe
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

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 12 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 89028 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 312.4 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14987 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 19 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 44. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 368 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `Anchor.tsx:402`: React Hook useEffect has a missing dependency: 'setCurrentActiveLink'
  - `Anchor.tsx:407`: React Hook useEffect has a missing dependency: 'updateInk'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, classNames, styles, children, offsetTop, bounds, affix, showInkInFixed, getContainer, onClick, items, direction, replace. _Effort: small._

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
    ScrollAreaCorner: [0.52, 0.77]
    SelectArrow: [0.52, 0.68]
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
| [ScrollAreaCorner](../mui-base-ui/base-ui-react-scrollareacorner.md) | @base-ui/react | React | 89.2 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in ScrollAreaCorner: what it is for and what it is made of. |
| [SelectArrow](../mui-base-ui/base-ui-react-selectarrow.md) | @base-ui/react | React | 83.7 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in SelectArrow: what it is for and what it is made of. |
| [Skeleton.Line](../rhodist-pilot-spark-web/spark-ui-components-skeleton-line.md) | @spark-ui/components | React | 74.9 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in Skeleton.Line: what it is for and what it is made of. |
| [Splitter](antd-splitter.md) | antd | React | 82.8 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in Splitter: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
