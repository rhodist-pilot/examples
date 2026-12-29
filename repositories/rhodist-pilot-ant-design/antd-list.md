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
rhodist version: source-104857db1256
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

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 262.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 35.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 679.8 KB of code from outside its repository, mostly from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Input count.** The component takes 21 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: extra (slot), loadMore (slot), header (slot), footer (slot). Rename them to match. _Effort: large._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, rootClassName, style, children, id, prefixCls. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 41 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 303 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 6 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.tsx:272`: React Hook useMemo has missing dependencies: 'grid.column', and 'grid'
  - `index.tsx:279`: React Hook useMemo has a complex expression in the dependency array.
  - `index.tsx:279`: Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`)
  - `index.tsx:305`: React Hook useMemo has a missing dependency: 'grid'
  - `index.tsx:306`: React Hook useMemo has a complex expression in the dependency array.
  - `index.tsx:306`: Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`)
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
