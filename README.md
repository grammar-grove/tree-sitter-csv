# tree-sitter-csv

[![CI](https://github.com/grammar-grove/tree-sitter-csv/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-csv/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for CSV, PSV and TSV, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter-grammars/tree-sitter-csv](https://github.com/tree-sitter-grammars/tree-sitter-csv) and detached from its fork network.
Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced
commit.

## Scope

Three grammars: `csv/` (comma), `psv/` (pipe) and `tsv/` (tab), sharing `common/define-grammar.js`. A field is `text`,
`number`, `float` or `boolean`; a field may be quoted and then hold the separator, line breaks and doubled quotes.

## Limitations

- The separator is fixed per grammar; semicolon-separated files parse as one field per line.
- A number with a leading `+` or an exponent (`+2`, `1e5`) is `text`.
- Blank lines are skipped.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
