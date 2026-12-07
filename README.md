# Agent examples

## Run the Python example

From the repository root with Python 3.13 installed:

```sh
cd python
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install --require-hashes -r requirements.txt
python main.py
```

In Windows PowerShell, create the environment with `py -3.13 -m venv .venv`
and activate it with `.\.venv\Scripts\Activate.ps1`.

To use a real model, follow the [OpenAI setup](docs/OPENAI_EXAMPLE.md).

## Run the TypeScript example

From the repository root with Node.js 22.18 or newer installed:

```sh
cd typescript
npm ci
npm start
```

For either example, check the console for two `execute_tool lookup_docs` spans
and a final line ending in a 32-digit hexadecimal trace ID.

## Export traces over OTLP/HTTP

In the same shell, set the endpoint for your collector:

```sh
export OTEL_TRACES_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

For PackDB Cloud, replace the localhost URL with your workspace's HTTPS ingest
base URL and have your secret manager set `OTEL_EXPORTER_OTLP_HEADERS` to
`x-api-key=<ingest key>`. If you have a full URL ending in `/v1/traces`, set
`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` to that URL.

Run `python main.py` or `npm start` again. In the PackDB dashboard, open
`/dashboard/traces/detail?trace=<trace-id>` with the printed ID. Verify that
the first lookup timed out and the second succeeded.
