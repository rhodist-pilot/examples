---
name: FloatingArrow
repository: floating-ui/floating-ui
source: dist/floating-ui.react.mjs
framework: React
written or installed: installed
author: atomiks
score: 82.14
findings:
  - component description
  - composed content
  - few todos
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - required input defaults
  - simple functions
  - small files
  - ssr compatibility
very similar components: none
component version: 0.26.16
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FloatingArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FloatingArrow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FloatingArrow"]{1.0000, 1.0000, 0.9250, 0.5079, 1.0000, 0.4833, 1.0000, 0.5500, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 160. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 3945 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 77 errors. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 77</summary>

  - `floating-ui.react.mjs:50`: Do not use `new Array(singleArgument)`.
  - `floating-ui.react.mjs:107`: Expected expression to be used
  - `floating-ui.react.mjs:133`: Expected expression to be used
  - `floating-ui.react.mjs:159`: Expected expression to be used
  - `floating-ui.react.mjs:182`: Expected expression to be used
  - `floating-ui.react.mjs:307`: Expected expression to be used
  - `floating-ui.react.mjs:490`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:576`: Expected expression to be used
  - `floating-ui.react.mjs:577`: Expected expression to be used
  - `floating-ui.react.mjs:613`: Expected expression to be used
  - `floating-ui.react.mjs:614`: Expected expression to be used
  - `floating-ui.react.mjs:622`: '\_extends' is a function.
  - `floating-ui.react.mjs:670`: Do not use `new Array(singleArgument)`.
  - `floating-ui.react.mjs:676`: Expected expression to be used
  - `floating-ui.react.mjs:682`: Do not use `new Array(singleArgument)`.
  - `floating-ui.react.mjs:688`: Expected expression to be used
  - `floating-ui.react.mjs:796`: Expected expression to be used
  - `floating-ui.react.mjs:839`: Expected expression to be used
  - `floating-ui.react.mjs:841`: Expected expression to be used
  - `floating-ui.react.mjs:1097`: Expected expression to be used
  - `floating-ui.react.mjs:1111`: Expected expression to be used
  - `floating-ui.react.mjs:1112`: Expected expression to be used
  - `floating-ui.react.mjs:1113`: Expected expression to be used
  - `floating-ui.react.mjs:1119`: Expected expression to be used
  - `floating-ui.react.mjs:1120`: Expected expression to be used
  - `floating-ui.react.mjs:1121`: Expected expression to be used
  - `floating-ui.react.mjs:1126`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:1126`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:1172`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:1172`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:1435`: Expected expression to be used
  - `floating-ui.react.mjs:1566`: 'timeoutId' is always 'undefined' because it's never assigned.
  - `floating-ui.react.mjs:1569`: Expected expression to be used
  - `floating-ui.react.mjs:1621`: Expected expression to be used
  - `floating-ui.react.mjs:1702`: React Hook useEffect has missing dependencies: 'focusManagerState', and 'focusManagerState.modal'
  - `floating-ui.react.mjs:1724`: React Hook useEffect has a complex expression in the dependency array.
  - `floating-ui.react.mjs:1741`: Expected expression to be used
  - `floating-ui.react.mjs:1744`: Expected expression to be used
  - `floating-ui.react.mjs:1756`: Expected expression to be used
  - `floating-ui.react.mjs:1759`: Expected expression to be used
  - `floating-ui.react.mjs:1760`: Expected expression to be used
  - `floating-ui.react.mjs:1926`: Expected expression to be used
  - `floating-ui.react.mjs:1930`: Expected expression to be used
  - `floating-ui.react.mjs:2094`: Expected expression to be used
  - `floating-ui.react.mjs:2097`: Expected expression to be used
  - `floating-ui.react.mjs:2113`: Expected expression to be used
  - `floating-ui.react.mjs:2116`: Expected expression to be used
  - `floating-ui.react.mjs:2450`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2486`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2579`: Expected expression to be used
  - `floating-ui.react.mjs:2581`: Expected expression to be used
  - `floating-ui.react.mjs:2679`: Expected expression to be used
  - `floating-ui.react.mjs:2681`: Expected expression to be used
  - `floating-ui.react.mjs:2693`: Expected expression to be used
  - `floating-ui.react.mjs:2694`: Expected expression to be used
  - `floating-ui.react.mjs:2719`: Expected expression to be used
  - `floating-ui.react.mjs:2720`: Expected expression to be used
  - `floating-ui.react.mjs:2725`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2725`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2725`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2725`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2755`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2783`: Expected expression to be used
  - `floating-ui.react.mjs:2801`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:2997`: Catch parameter 'e' is caught but never used.
  - `floating-ui.react.mjs:3080`: Expected expression to be used
  - `floating-ui.react.mjs:3083`: Do not use `new Array(singleArgument)`.
  - `floating-ui.react.mjs:3235`: Expected expression to be used
  - `floating-ui.react.mjs:3269`: Expected expression to be used
  - `floating-ui.react.mjs:3446`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:3446`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:3614`: Expected expression to be used
  - `floating-ui.react.mjs:3676`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:4054`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:4054`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:4206`: Functions returned from `useEffectEvent` must not be included in the dependency array.
  - `floating-ui.react.mjs:4241`: Functions returned from `useEffectEvent` must not be included in the dependency array.

  </details>
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: style. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required input 'context', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 144572 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19320 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 0.24.8 | installed from floating-ui/floating-ui | 81.5 |

## Similarity

```mermaid
quadrantChart
    title FloatingArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FloatingArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    BorderBeam: [0.37, 0.38]
    BorderBeamEffect: [0.37, 0.37]
    NavigationMenuIndicator: [0.37, 0.37]
    AccordionDemoCustom: [0.35, 0.16]
    AccordionDemoMultiple: [0.35, 0.16]
    AccordionDemoSingle: [0.35, 0.16]
    CheckboxDemoCustom: [0.35, 0.18]
    DemoContainer: [0.35, 0.22]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BorderBeam](../rhodist-pilot-ant-design/antd-borderbeam.md) | antd | React | 74.8 | Both can appear elsewhere on the page, be hidden and appear only sometimes. | Only this one has an icon that can be hidden and draw a picture. Only BorderBeam can show content. Not found in either: what it is for and what it is made of. |
| [BorderBeamEffect](../rhodist-pilot-ant-design/antd-borderbeameffect.md) | antd | React | 74.5 | Both can appear elsewhere on the page, be hidden and appear only sometimes. | Only this one has an icon that can be hidden and draw a picture. Only BorderBeamEffect can show content. Not found in either: what it is for and what it is made of. |
| [NavigationMenuIndicator](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuindicator.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, be hidden and appear only sometimes. | Only this one has an icon that can be hidden and draw a picture. Only NavigationMenuIndicator can show content. Not found in either: what it is for and what it is made of. |
| [AccordionDemoCustom](../rhodist-pilot-bits-ui/docs-accordiondemocustom.md) | docs | Svelte | 61.5 | Both can appear only sometimes, and have an icon that can be hidden and draw a picture. | Only this one can appear elsewhere on the page. Only AccordionDemoCustom can show content. Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustom: what it is for. |
| [AccordionDemoMultiple](../rhodist-pilot-bits-ui/docs-accordiondemomultiple.md) | docs | Svelte | 61.5 | Both can appear only sometimes, and have an icon that can be hidden and draw a picture. | Only this one can appear elsewhere on the page. Only AccordionDemoMultiple can show content. Not found in this one: what it is for and what it is made of. Not found in AccordionDemoMultiple: what it is for. |
| [AccordionDemoSingle](../rhodist-pilot-bits-ui/docs-accordiondemosingle.md) | docs | Svelte | 61.5 | Both can appear only sometimes, and have an icon that can be hidden and draw a picture. | Only this one can appear elsewhere on the page. Only AccordionDemoSingle can show content. Not found in this one: what it is for and what it is made of. Not found in AccordionDemoSingle: what it is for. |
| [CheckboxDemoCustom](../rhodist-pilot-bits-ui/docs-checkboxdemocustom.md) | docs | Svelte | 62.7 | Both can appear only sometimes, and have an icon that can be hidden and draw a picture. | Only this one can appear elsewhere on the page. Only CheckboxDemoCustom can show content. Not found in either: what it is for and what it is made of. |
| [DemoContainer](../rhodist-pilot-bits-ui/docs-democontainer.md) | docs | Svelte | 65.4 | Both can appear only sometimes, and have an icon that can be hidden and draw a picture. | Only this one can appear elsewhere on the page. Only DemoContainer can show content. Not found in this one: what it is for and what it is made of. Not found in DemoContainer: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
