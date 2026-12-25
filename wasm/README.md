# @jeiea/tree-sitter-bash

WebAssembly build of [tree-sitter-bash](https://github.com/tree-sitter/tree-sitter-bash) for
`web-tree-sitter`, built from [jeiea/tree-sitter-bash](https://github.com/jeiea/tree-sitter-bash).

## Changes from upstream v0.25.1

- [PR #353](https://github.com/tree-sitter/tree-sitter-bash/pull/353): a heredoc line can pipe
  onward after file redirects, as in `cat <<EOF 2>&1 | tail -1`.
- `-` and `-2` stay command arguments before redirects, as in `tar xf - 2>&1` and `cat -2>out`.
- A completed pipeline ends at the newline even when the next line contains `&&`, `||`, or a redirect.

## Switching back

Use the upstream package once these changes are released.

## Publish

Run `npm publish` in this directory. `prepack` builds the wasm from the committed parser with the
tree-sitter CLI version pinned there and copies the license. Versions are
`<upstream version>-jeiea.<n>`.
