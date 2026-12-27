---
"@choo-choo/core": minor
"@choo-choo/parser-peg": minor
"@choo-choo/parser-python-peg": minor
---

Represent positive and negative PEG lookahead as non-consuming assertions in the IR and render them separately from the main rail. Parsers now return `lookahead` nodes instead of labelled `group` nodes for `&` and `!`.
