# Blood AI

Encode non-streaming chat requests and decode assistant text from OpenAI-compatible and Ollama JSON responses. Uses the official std.json implementation instead of a new JSON library.

## Installation and testing

Clone this repository, install [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), then run:

```sh
blood check
blood lint
blood test --engine vm
```

Use the package's exported functions: `encode_request(model, messages), decode_openai(body), decode_ollama(body)`.
See the executable examples in `lib.blood` tests. No external dependencies are required.

## Status

Working, narrowly scoped pre-alpha Blood library. See [TEST-RESULTS.txt](TEST-RESULTS.txt) for the executed compiler and VM results. Native executable tests still require Clang 16+; real external integration has not been verified.

Transport/authentication not implemented; caller supplies HTTP responses. No API calls, streaming, tool calls, retries, or hosted service.

Blood itself is pre-alpha and its upstream cryptography/TLS is unaudited. No production-funds use.

## Ecosystem

Published independently by Sami Ahmed. Related: [Blood Crypto SDK](https://github.com/SamiAhmed7777/blood-crypto-sdk), [Blood Explorer](https://github.com/SamiAhmed7777/blood-explorer), [Blood Wallet](https://github.com/SamiAhmed7777/blood-wallet), [Blood EVM](https://github.com/SamiAhmed7777/blood-evm).

## License

MIT.
