# Development checks

Install both sets of dependencies using the [setup instructions](README.md).
Activate the Python environment and run these commands from the repository root:

```sh
python scripts/check_source_headers.py
python -m unittest discover -s python
npm --prefix typescript run format:check
npm --prefix typescript run check
npm --prefix typescript test
python -m unittest discover -s tests
```

Keep SDK setup in the launchers. Preserve span names, parent relationships,
call IDs and OTLP settings when changing an example. Use synthetic inputs in
tests and omit message bodies from telemetry.

Use [source notices](docs/SOURCE_HEADERS.md) for new files. Preserve third-party
notices. Add comments only for important rationale or invariants. Test failure
paths and maintain at least 80% line coverage per example source file.

Review licenses and advisories when updating dependencies. To regenerate the
Python lock, run:

```sh
uv pip compile python/requirements.in --python 3.13 --universal --generate-hashes --no-header -o python/requirements.txt
```

Pin workflow actions to a full commit SHA with the exact release tag in the
same-line comment. Run Ruff and Prettier before submitting. Record compatibility
changes in CHANGELOG.md and include validation and provenance in the pull request.
Verify the Cloud setup before tagging a release and after changes to dashboard
or ingest authentication.
