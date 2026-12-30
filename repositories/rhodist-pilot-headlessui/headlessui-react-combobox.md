---
name: Combobox
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/combobox/combobox.tsx
framework: React
written or installed: written
owner: none
score: 70.28
findings:
  - component description
  - deprecation hygiene
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Combobox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Combobox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Combobox"]{1.0000, 0.8321, 0.0714, 0.8308, 0.8572, 0.5333, 1.0000, 1.0000, 0.4118, 0.6250, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: nullable. Mark each one as deprecated and name its replacement. _Effort: small._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, children, refName, value, defaultValue, onChange, by, nullable, multiple, disabled, invalid, form, name, immediate, virtual, onClose, \_\_demoMode. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 69 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1255 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 5 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `combobox.tsx:341`: React Hook useCallback has missing dependencies: 'data.mode', and 'compare'
  - `combobox.tsx:1348`: React Hook useCallback has a missing dependency: 'data'
  - `combobox.tsx:1360`: React Hook useMemo has unnecessary dependency: data.virtual.options
  - `combobox.tsx:1455`: React Hook useCallback has a missing dependency: 'machine.selectors'
  - `combobox.tsx:1482`: React Hook useCallback has a missing dependency: 'machine.selectors'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 144.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 334.4 KB of code from outside its repository, mostly from @floating-ui/react, @react-aria/interactions, @floating-ui/core. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ComboboxContext.Provider"] --> c["Combobox"]
  p1["ComboboxDataContext.Provider"] --> c
  p2["FloatingProvider"] --> c
  p3["FormFields"] --> c
  p4["OpenClosedProvider"] --> c
  c --> u0["App"]
  c --> u1["Home · playground-react"]
  c --> u2["Home · playground-react"]
  c --> u3["Home · playground-react"]
  c --> u4["Home · playground-react"]
  c --> u5["Home · playground-react"]
  c --> u6["Home · playground-react"]
  c --> u7["Home · playground-react"]
  c --> u8["Home · playground-react"]
```

**Components built on Combobox**

- [App](playground-react-playgrounds-react-page-examples-combinations-form-app.md)
- [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md)
- [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md)
- [Home · playground-react](playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md)
- [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md)
- [Home · playground-react](playground-react-react-page-examples-combobox-combobox-virtualized-cded9e83-home.md)

## Similarity

```mermaid
quadrantChart
    title Combobox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Combobox: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.46, 0.64]
    FormFields: [0.46, 0.37]
    Listbox: [0.46, 0.59]
    RadioGroup: [0.46, 0.62]
    Switch: [0.46, 0.63]
    BorderBeam: [0.33, 0.58]
    BorderBeamEffect: [0.33, 0.57]
    NavigationMenuIndicator: [0.33, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox](headlessui-react-checkbox.md) | @headlessui/react | React | 78.5 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [FormFields](headlessui-react-formfields.md) | @headlessui/react | React | 62.7 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [Listbox](headlessui-react-listbox.md) | @headlessui/react | React | 75.7 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [RadioGroup](headlessui-react-radiogroup.md) | @headlessui/react | React | 77.6 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [Switch](headlessui-react-switch.md) | @headlessui/react | React | 78.2 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [BorderBeam](../rhodist-pilot-ant-design/antd-borderbeam.md) | antd | React | 74.8 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Only this one can be read-only. Not found in this one: what it is for. Not found in BorderBeam: what it is for and what it is made of. |
| [BorderBeamEffect](../rhodist-pilot-ant-design/antd-borderbeameffect.md) | antd | React | 74.5 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Only this one can be read-only. Not found in this one: what it is for. Not found in BorderBeamEffect: what it is for and what it is made of. |
| [NavigationMenuIndicator](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuindicator.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Only this one can be read-only. Not found in this one: what it is for. Not found in NavigationMenuIndicator: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
