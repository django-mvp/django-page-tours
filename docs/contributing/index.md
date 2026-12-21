# Contributing

For anyone working on the package itself.

Everyone taking part follows the
[code of conduct](https://github.com/django-mvp/.github/blob/main/CODE_OF_CONDUCT.md), which also
says where to report a problem with someone's conduct.

```{toctree}
:maxdepth: 1

set-up-a-development-environment
run-the-tests-and-checks
standards/testing
standards/code-documentation
standards/documentation
standards/django
```

## Recording a change

Changes are recorded as a file in `changelog.d/`, not as an edit to `CHANGELOG.md`. Run `uvx --from "scriv[toml]" scriv create` and describe the change under a heading such as `### Added`, `### Changed` or `### Fixed`. Releasing collects the files into `CHANGELOG.md`.

The [roadmap](https://github.com/django-mvp/django-page-tours/blob/main/docs/ROADMAP.md) sets out
what is built next.
