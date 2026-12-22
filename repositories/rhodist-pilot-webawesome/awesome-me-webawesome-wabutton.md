---
name: WaButton
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/button/button.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.1
findings:
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - labels from page
  - no known vulnerabilities
  - simple functions
  - ssr compatibility
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# WaButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaButton"]{0.8421, 1.0000, 0.7848, 0.2727, 0.8000, 0.1667, 0.8042, 0.5000, 1.0000, 0.6250, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 171278 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 33897 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default, loading. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Input count.** The component takes 22 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withCaret / withEnd / withStart. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: title. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · bits-ui: [0.49, 0.42]
    Button · fixture/calibration-angular: [0.45, 0.88]
    Button · fixture/calibration-lit: [0.45, 0.87]
    Button · fixture/calibration-react: [0.45, 0.89]
    Button · fixture/calibration-svelte: [0.45, 0.90]
    Button · fixture/calibration-svelte4: [0.45, 0.91]
    Button · fixture/calibration-vue: [0.45, 0.91]
    Button · fixture/calibration-webcomponents: [0.45, 0.88]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button · bits-ui](../rhodist-pilot-bits-ui/bits-ui-button.md) | bits-ui | Svelte | 68.5 | Both are buttons. Both have a button that can go somewhere, take focus, be disabled and show content. | Only this one has a button that can download a file, work in a form and open somewhere else. |
| [Button · @fixture/calibration-angular](../rhodist-pilot-known-components/fixture-calibration-angular-button.md) | @fixture/calibration-angular | Angular | 95.8 | Both are buttons. Both have a button that can show that it is busy, carry a label, be disabled and show content. | Only this one has a button that can download a file, work in a form and open somewhere else. Only Button · @fixture/calibration-angular has a button that can stay pressed and respond to keys, and has text that can be hidden. |
| [Button · @fixture/calibration-lit](../rhodist-pilot-known-components/fixture-calibration-lit-button.md) | @fixture/calibration-lit | Lit | 95.1 | Both are buttons. Both have a button that can show that it is busy, carry a label, be disabled and show content. | Only this one has a button that can download a file, work in a form and open somewhere else. Only Button · @fixture/calibration-lit has a button that can stay pressed and respond to keys, and has text that can be hidden. |
| [Button · @fixture/calibration-react](../rhodist-pilot-known-components/fixture-calibration-react-button.md) | @fixture/calibration-react | React | 96.6 | Both are buttons. Both have a button that can show that it is busy, carry a label, be disabled and show content. | Only this one has a button that can download a file, work in a form and open somewhere else. Only Button · @fixture/calibration-react has a button that can stay pressed and respond to keys, and has text that can be hidden. |
| [Button · @fixture/calibration-svelte](../rhodist-pilot-known-components/fixture-calibration-svelte-button.md) | @fixture/calibration-svelte | Svelte | 97.2 | Both are buttons. Both have a button that can show that it is busy, carry a label, be disabled and show content. | Only this one has a button that can download a file, work in a form and open somewhere else. Only Button · @fixture/calibration-svelte has a button that can stay pressed and respond to keys, and has text that can be hidden. |
| [Button · @fixture/calibration-svelte4](../rhodist-pilot-known-components/fixture-calibration-svelte4-button.md) | @fixture/calibration-svelte4 | Svelte | 97.9 | Both are buttons. Both have a button that can show that it is busy, carry a label, be disabled and show content. | Only this one has a button that can download a file, work in a form and open somewhere else. Only Button · @fixture/calibration-svelte4 has a button that can stay pressed and respond to keys, and has text that can be hidden. |
| [Button · @fixture/calibration-vue](../rhodist-pilot-known-components/fixture-calibration-vue-button.md) | @fixture/calibration-vue | Vue | 97.9 | Both are buttons. Both have a button that can show that it is busy, carry a label, be disabled and show content. | Only this one has a button that can download a file, work in a form and open somewhere else. Only Button · @fixture/calibration-vue has a button that can stay pressed and respond to keys, and has text that can be hidden. |
| [Button · @fixture/calibration-webcomponents](../rhodist-pilot-known-components/fixture-calibration-webcomponents-button.md) | @fixture/calibration-webcomponents | Web Components | 95.8 | Both are buttons. Both have a button that can show that it is busy, carry a label, be disabled and show content. | Only this one has a button that can download a file, work in a form and open somewhere else. Only Button · @fixture/calibration-webcomponents has a button that can stay pressed and respond to keys, and has text that can be hidden. |
