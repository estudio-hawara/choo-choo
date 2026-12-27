# @choo-choo/core

## 0.3.0

### Minor Changes

- [#32](https://github.com/estudio-hawara/choo-choo/pull/32) [`0322c89`](https://github.com/estudio-hawara/choo-choo/commit/0322c89df64df4deda9b1fef5a730499f00a9d44) Thanks [@elcapo](https://github.com/elcapo)! - Represent positive and negative PEG lookahead as non-consuming assertions in the IR and render them separately from the main rail. Parsers now return `lookahead` nodes instead of labelled `group` nodes for `&` and `!`.

## 0.2.1

### Patch Changes

- [#19](https://github.com/estudio-hawara/choo-choo/pull/19) [`6afe0b3`](https://github.com/estudio-hawara/choo-choo/commit/6afe0b33b2dac86dda3b1aa92bb46749fffd5222) Thanks [@elcapo](https://github.com/elcapo)! - fix rendering order so rails always paint behind boxes

## 0.2.0

### Minor Changes

- [#16](https://github.com/estudio-hawara/choo-choo/pull/16) [`5b72ad0`](https://github.com/estudio-hawara/choo-choo/commit/5b72ad02438c8513b901bc947c601b6b85e656d5) Thanks [@elcapo](https://github.com/elcapo)! - add an option to allow centering choices

## 0.1.1

### Patch Changes

- [#7](https://github.com/estudio-hawara/choo-choo/pull/7) [`a70c639`](https://github.com/estudio-hawara/choo-choo/commit/a70c63981a2a7c354a5dd507f1e29b260ba480c8) Thanks [@elcapo](https://github.com/elcapo)! - Add a package-level README with install instructions, a minimal example, and links to the documentation and repository.

## 0.1.0

### Minor Changes

- [`4c7f1b9`](https://github.com/estudio-hawara/choo-choo/commit/4c7f1b907ba28daa86399ddf7a89a5df06238fd2) Thanks [@elcapo](https://github.com/elcapo)! - Initial public release (`0.1.0`).
  - `@choo-choo/core`: IR, manual builder, pure SVG renderer, `composeRule()` transform, shared `styles.css`. Zero runtime dependencies.
  - `@choo-choo/parser-utils`: shared reader, tokenizer, specification, and error primitives for grammar parsers.
  - `@choo-choo/parser-ebnf`: ISO/IEC 14977 EBNF parser.
  - `@choo-choo/parser-antlr`: ANTLR4 grammar parser.
  - `@choo-choo/parser-peg`: PEG (peggy / PEG.js dialect) parser.
  - `@choo-choo/vanilla`: `<choo-choo>` custom element and imperative `mount()` helper.
  - `@choo-choo/react`: SSR-safe React `<ChooChoo>` component.
  - `@choo-choo/vue`: SSR-safe Vue 3 `<ChooChoo>` component.
  - `@choo-choo/astro`: SSR-only Astro `<ChooChoo>` component, published source-only.
