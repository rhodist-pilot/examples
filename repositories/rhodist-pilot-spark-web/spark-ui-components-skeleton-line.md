---
name: Skeleton.Line
repository: rhodist-pilot/spark-web
source: packages/components/src/skeleton/SkeletonItem.tsx
framework: React
written or installed: written
owner: none
score: 74.86
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Skeleton.Line

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Skeleton.Line
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Skeleton.Line"]{1.0000, 1.0000, 0.6667, 0.6458, 0.7000, 0.1667, 1.0000, 0.8819, 0.0000, 0.1667, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: lines, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SkeletonItem.tsx:81`: Do not use `new Array(singleArgument)`.
  - `SkeletonItem.tsx:81`: Using a spread operator here creates a new array unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["SkeletonItem"] --> c["Skeleton.Line"]
  c --> u0["A11ySkeleton"]
```

**Components built on Skeleton.Line**

- [A11ySkeleton](spark-a11yskeleton.md)

## Similarity

```mermaid
quadrantChart
    title Skeleton.Line
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Skeleton.Line: [0.93, 0.50] radius: 8, color: #1a7f37
    Affix: [0.52, 0.57]
    Anchor: [0.52, 0.49]
    CalendarHeading: [0.52, 0.39]
    CommandGroup: [0.52, 0.43]
    CommandSeparator: [0.52, 0.42]
    DateRangeFieldDemo: [0.52, 0.25]
    DateRangePickerDemo: [0.52, 0.24]
    Folder: [0.52, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Affix](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |
| [Anchor](../rhodist-pilot-ant-design/antd-anchor.md) | antd | React | 74.2 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Anchor: what it is for. |
| [CalendarHeading](../rhodist-pilot-bits-ui/bits-ui-calendarheading.md) | bits-ui | Svelte | 68.1 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CalendarHeading: what it is for. |
| [CommandGroup](../rhodist-pilot-bits-ui/bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandGroup: what it is for. |
| [CommandSeparator](../rhodist-pilot-bits-ui/bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandSeparator: what it is for. |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [Folder](../ant-design-x/ant-design-x-folder.md) | @ant-design/x | React | 64.3 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
