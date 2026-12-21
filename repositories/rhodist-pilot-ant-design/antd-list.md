---
name: List
repository: rhodist-pilot/ant-design
source: components/list/index.tsx
framework: React
written or installed: written
owner: none
score: 80.28
findings:
  - accessibility tests
  - component description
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
  - small files
  - translatable text
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# List

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title List
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["List"]{1.0000, 1.0000, 0.6667, 0.7411, 0.6769, 0.5000, 0.7492, 1.0000, 0.6000, 0.2381, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 261973 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 35675 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 679.8 KB of code from outside its repository, most of it from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Input count.** The component takes 21 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: extra (slot), loadMore (slot), header (slot), footer (slot). _Effort: large._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bordered, className, rootClassName, style, children, dataSource, extra, grid, id, itemLayout, loading, loadMore, pagination, prefixCls, rowKey, renderItem, size, split, header, footer, locale. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 41. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 303 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 6 errors. This does not affect the score. _Effort: medium._
  - `index.tsx:272`: React Hook useMemo has missing dependencies: 'grid.column', and 'grid'
  - `index.tsx:279`: React Hook useMemo has a complex expression in the dependency array.
  - `index.tsx:279`: Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`)
  - `index.tsx:305`: React Hook useMemo has a missing dependency: 'grid'
  - `index.tsx:306`: React Hook useMemo has a complex expression in the dependency array.
  - `index.tsx:306`: Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`)
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DefaultRenderEmpty"] --> c["List"]
  p1["ListContext.Provider"] --> c
  p2["Pagination"] --> c
  p3["React.Fragment"] --> c
  p4["Row"] --> c
  p5["Spin"] --> c
```

## Similarity

```mermaid
quadrantChart
    title List
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    List: [0.93, 0.50] radius: 8, color: #1a7f37
    InternalTable: [0.52, 0.34]
    Mentions: [0.52, 0.44]
    Spin: [0.52, 0.59]
    Table: [0.52, 0.36]
    Indicator: [0.42, 0.18]
    Looper: [0.42, 0.17]
    Progress: [0.39, 0.28]
    ProgressIcon: [0.33, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InternalTable](antd-internaltable.md) | antd | React | 70.7 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [Mentions](antd-mentions.md) | antd | React | 76.4 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [Spin](antd-spin.md) | antd | React | 85.6 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [Table](antd-table.md) | antd | React | 71.7 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [Indicator](antd-indicator.md) | antd | React | 61.0 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy and announce changes, and has an image that can show an image or media. Not found in either: what it is for. |
| [Looper](antd-looper.md) | antd | React | 60.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy and announce changes, and has an image that can show an image or media. Not found in either: what it is for. |
| [Progress](antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy and announce changes, and has an image that can show an image or media. Not found in this one: what it is for. |
| [ProgressIcon](antd-progressicon.md) | antd | React | 79.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one can show that it is busy and announce changes, and has an image that can show an image or media. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
