# Run the OpenAI tool-call example

1. Complete the [Python setup](../README.md#run-the-python-example). Stay in
   the `python` directory with the virtual environment active.
2. Use your secret manager to set `OPENAI_API_KEY` and set `OPENAI_MODEL` to
   a model in your account that supports function calling.
3. Run the example. Each run makes one billable Responses API request.

   ```sh
   python openai_example.py
   ```

4. Check the trace for a model span and two `execute_tool lookup_docs` spans
   with the same tool-call ID. The first attempt should show a timeout and the
   second should succeed.
