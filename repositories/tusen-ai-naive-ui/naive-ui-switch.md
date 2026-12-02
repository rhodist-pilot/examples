---
component: tusen-ai/naive-ui#src/switch/src/Switch.tsx:Switch
name: Switch
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 62.47
dimensions:
  accessibility: 0.72
  api-design: 0.657
  code-quality: 0.8419
  composition: 0.6
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.7687
  resilience: 0.7857
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.2222
findings: 18
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - deprecation-hygiene
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - form-field-name
  - form-integration
  - input-documentation
  - semantic-elements
  - semver-compliance
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/checkbox/src/Checkbox.tsx:Checkbox
  - tusen-ai/naive-ui#src/legacy-transfer/src/Transfer.tsx:Transfer
  - tusen-ai/naive-ui#src/transfer/src/Transfer.tsx:Transfer
  - tusen-ai/naive-ui#src/dynamic-tags/src/DynamicTags.tsx:DynamicTags
  - tusen-ai/naive-ui#src/slider/src/Slider.tsx:Slider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b00a819f6c7b
---

# Switch

[← all components](../../README.md) · 62.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Switch"]{0.720, 1.000, 0.657, 0.143, 0.000, 0.769, 0.842, 1.000, 0.786, 0.600, 0.222, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 8 · 1 could not be checked | 72%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 66%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 77% |
| Code Quality | 0.08 | 70% | 7 of 8 | 84% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 79% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | 1 of 3 | 22%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Deprecations | Versioning & Stability | 0% | Every deprecated input is marked as deprecated and says what to use instead. | Annotate deprecated inputs and include migration guidance naming what to use instead: onChange. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, value, loading, defaultValue, disabled, round, onUpdate:value, onUpdateValue, checkedValue, uncheckedValue, railStyle, rubberBand, spinProps, onChange. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 15% | No function in the component is too complex to follow. | The most complex function scores 27 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Typed inputs | API Design | 21% | Every input declares its type. | Add types to every public input. Untyped: size, value, defaultValue, disabled, onUpdate:value, onUpdateValue, checkedValue, uncheckedValue, railStyle, spinProps, onChange. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                     onFocus onBlur onKeyup onKeydown  ·  role="switch"  ·  aria-checked="(dynamic)"
└─ div                  aria-hidden="true"
   ├─ checkedSlot
   └─ div
      ├─ iconSlot
      ├─ checkedSlot
      └─ uncheckedSlot
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Interactive, with no accessible name.
- (~) **checkedSlot** — Rhodist could not tell what kind of element \<checkedSlot> is.
- (~) **iconSlot** — Rhodist could not tell what kind of element \<iconSlot> is.
- (~) **checkedSlot** — Rhodist could not tell what kind of element \<checkedSlot> is.
- (~) **uncheckedSlot** — Rhodist could not tell what kind of element \<uncheckedSlot> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Switch · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.82, 0.57]
    Transfer · naive-ui: [0.71, 0.42]
    Transfer · naive-ui: [0.68, 0.34]
    DynamicTags: [0.39, 0.27]
    Slider: [0.29, 0.27]
    RadioGroup: [0.15, 0.52]
    InputNumber: [0.15, 0.10]
    PopselectPanel: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [Checkbox](naive-ui-checkbox.md) |
| 0.41 | 1 | [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) |
| 0.41 | 1 | [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.44 | 1 | [DynamicTags](naive-ui-dynamictags.md) |
| 0.45 | 1 | [Slider](naive-ui-slider.md) |
| 0.46 | 1 | [RadioGroup](naive-ui-radiogroup.md) |
| 0.46 | 1 | [InputNumber](naive-ui-inputnumber.md) |
| 0.47 | 1 | [PopselectPanel](naive-ui-popselectpanel.md) |
| 0.47 | 1 | [Calendar](naive-ui-calendar.md) |
| 0.47 | 1 | [FloatButton](naive-ui-floatbutton.md) |
| 0.48 | 1 | [CheckboxGroup](naive-ui-checkboxgroup.md) |
| 0.48 | 1 | [Carousel](naive-ui-carousel.md) |
| 0.48 | 2 | [NButton](naive-ui-nbutton.md), [XButton](naive-ui-xbutton.md) |
| 0.48 | 1 | [ColorInput](naive-ui-colorinput.md) |
| 0.48 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.49 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.49 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.49 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.49 | 1 | [Rate](naive-ui-rate.md) |
| 0.49 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.49 | 1 | [InputOtp](naive-ui-inputotp.md) |
| 0.49 | 1 | [TreeNodeSwitcher](naive-ui-treenodeswitcher.md) |
| 0.49 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.49 | 1 | [ColorInputUnit](naive-ui-colorinputunit.md) |
| 0.50 | 1 | [TreeSelect](naive-ui-treeselect.md) |
| 0.50 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.50 | 1 | [Tabs](naive-ui-tabs.md) |
| 0.50 | 1 | [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.50 | 1 | [Progress](naive-ui-progress.md) |
| 0.50 | 1 | [AutoComplete](naive-ui-autocomplete.md) |
| 0.50 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.50 | 1 | [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) |
| 0.50 | 1 | [FilterMenu](naive-ui-filtermenu.md) |
| 0.50 | 1 | [ColorPicker](naive-ui-colorpicker.md) |
| 0.50 | 1 | [WaLightboxItem](../shoelace-style-webawesome/awesome-me-webawesome-walightboxitem.md) |
| 0.50 | 1 | [Month](naive-ui-month.md) |
| 0.50 | 1 | [Badge](naive-ui-badge.md) |
| 0.50 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.50 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/switch/src/Switch.tsx`
- Read on 2026-12-02
- Fingerprint `b00a819f6c7b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
