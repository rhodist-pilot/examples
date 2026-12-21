---
name: BorderBeam
repository: rhodist-pilot/ant-design
source: components/border-beam/BorderBeam.tsx
framework: React
written or installed: written
owner: none
score: 74.79
findings:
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
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# BorderBeam

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BorderBeam
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BorderBeam"]{1.0000, 0.6500, 0.7443, 0.7000, 0.5000, 0.8750, 1.0000, 0.0000, 0.0455, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 10 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 44489 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 185.4 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7738 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, children, color, count, duration, items, lineWidth, outset, size. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BorderBeamEffect"] --> c["BorderBeam"]
```

## Similarity

```mermaid
quadrantChart
    title BorderBeam
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BorderBeam: [0.93, 0.50] radius: 8, color: #1a7f37
    BorderBeamEffect: [0.61, 0.50]
    NavigationMenuIndicator: [0.61, 0.49]
    DialogBackdrop: [0.51, 0.63]
    SelectSeparator: [0.51, 0.42]
    AlertDialogPortal: [0.39, 0.43]
    Announce: [0.39, 0.56]
    ComboboxOptions: [0.39, 0.45]
    ContextMenuPortal: [0.39, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BorderBeamEffect](antd-borderbeameffect.md) | antd | React | 74.5 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [NavigationMenuIndicator](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuindicator.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DialogBackdrop](../rhodist-pilot-headlessui/headlessui-vue-dialogbackdrop.md) | @headlessui/vue | Vue | 82.5 | Both can appear elsewhere on the page, be hidden and show content. | Only this one can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [SelectSeparator](../rhodist-pilot-primitives/radix-ui-react-select-selectseparator.md) | @radix-ui/react-select | React | 70.3 | Both can appear elsewhere on the page, be hidden and show content. | Only this one can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can be hidden. Not found in either: what it is for and what it is made of. |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in Announce: what it is for. |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-react-comboboxoptions.md) | @headlessui/react | React | 71.6 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in ComboboxOptions: what it is for. |
| [ContextMenuPortal](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuportal.md) | @radix-ui/react-context-menu | React | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in ContextMenuPortal: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
