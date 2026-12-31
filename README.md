# Blood AI

Encode non-streaming chat requests and decode assistant text and structured function calls from OpenAI-compatible and Ollama JSON responses. Uses the official std.json implementation instead of a new JSON library.

## Installation and testing

Clone this repository, install [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), then run:

```sh
blood check
blood lint
blood test --engine vm
```

Use the package's exported functions: `encode_request(model, messages), decode_openai(body), decode_ollama(body)`.
See the executable examples in `lib.blood` tests. No external dependencies are required.

## Tool conversations

Use `Provider.OpenAI` for Chat Completions or `Provider.Ollama` for native
/api/chat. See [fixtures.blood](fixtures.blood) for executable examples.

1. Define a trusted catalog of `Tool` values. Each tool has a unique name,
   description and a list of named parameters. The library generates a closed
   object schema and uses the same definitions to validate arguments. Supported
   fields are strings, signed 64-bit integers, JSON numbers and booleans.
   Required fields must exist. Unknown and duplicate members fail. Nested
   schemas, enums, ranges and application-specific checks are outside this subset.
2. Call `encode_tools(provider, model, history, tools, [])` with ordinary
   system/user/assistant messages. Send the returned JSON through your transport.
3. Call `decode_turn(provider, body, tools)`. It reads the first OpenAI choice
   or Ollama message. An empty calls vector means a text reply. Otherwise
   retain the full turn, including any text. One invalid call rejects the batch.
4. Apply host policy before dispatch. Collect one `ToolResult` per call with
   the original ID and string content. Append a `Round { turn, results }` to
   the completed rounds and pass them all to `encode_tools` with the same
   history and catalog. Results can arrive in any order. Keep a host-side
   round limit and treat returned content as untrusted data.

OpenAI expects JSON strings for arguments and unique nonblank IDs within
a turn. Replies use `tool_call_id`. Ollama takes argument objects. The
adapter uses an incoming ID when supplied or assigns `ollama-0`, `ollama-1`,
etc. locally. Ollama replies use `tool_name` in original call order. Keep IDs
scoped to the turn, separate from transport request IDs.

### Offline MCP example

[mcp_example.blood](mcp_example.blood) uses the forecast catalog in
[fixtures.blood](fixtures.blood). For each approved call, pass a fresh
host-generated RPC ID to `prepare_forecast`. It rechecks the fixed allowlist
and builds a JSON-RPC `tools/call` request. An initialized MCP client can
send it to a configured server. Keep the original call indexed by RPC ID,
then use `forecast_result` on the matching reply. The test substitutes a
fixture for transport. No shell, network, dynamic command dispatch or model-
supplied approval is involved. The host must decide how to handle denial,
timeouts, RPC failures and sensitive output.

## Status

Working, narrowly scoped pre-alpha Blood library. See [TEST-RESULTS.txt](TEST-RESULTS.txt) for the executed compiler and VM results. Native tests require Clang 16+. Live provider and MCP integration remain unverified.

Transport/authentication not implemented; caller supplies HTTP responses. No API calls, streaming, retries, or hosted service.

Blood itself is pre-alpha and its upstream cryptography/TLS is unaudited. No production-funds use.

## Ecosystem

Published independently by Sami Ahmed. Related: [Blood Crypto SDK](https://github.com/SamiAhmed7777/blood-crypto-sdk), [Blood Explorer](https://github.com/SamiAhmed7777/blood-explorer), [Blood Wallet](https://github.com/SamiAhmed7777/blood-wallet), [Blood EVM](https://github.com/SamiAhmed7777/blood-evm).

## License

MIT.
