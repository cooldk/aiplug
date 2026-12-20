<div align="center">

  <h1>aiplug</h1>

  <p>
    <b>Universal AI provider transport layer and OpenAI-compatible HTTP gateway.</b><br/>
    Unifies 430+ official cloud and local AI providers behind one consistent TypeScript runtime and CLI.
  </p>

  <p>
    <a href="https://www.npmjs.com/package/aiplug"><img src="https://img.shields.io/npm/v/aiplug.svg?style=flat-square&color=CB3837" alt="npm version"></a>
    <a href="https://www.npmjs.com/package/aiplug?activeTab=versions"><img src="https://img.shields.io/npm/dm/aiplug.svg?style=flat-square&color=38bd24" alt="monthly downloads"></a>
    <a href="https://github.com/docmd-io/aiplug"><img src="https://img.shields.io/github/stars/docmd-io/aiplug?style=flat-square&logo=github" alt="GitHub stars"></a>
    <a href="https://github.com/docmd-io/aiplug/blob/main/LICENSE"><img src="https://img.shields.io/github/license/docmd-io/aiplug.svg?style=flat-square&color=A31F34" alt="MIT licence"></a>
  </p>

  <p><b>
    <a href="https://docs.docmd.io/aiplug/">Documentation</a> &nbsp;•&nbsp;
    <a href="https://github.com/docmd-io/aiplug/blob/main/PROVIDERS.md">Providers</a> &nbsp;•&nbsp;
    <a href="https://www.npmjs.com/package/aiplug">npm</a> &nbsp;•&nbsp;
    <a href="https://github.com/docmd-io/aiplug/issues">Issues</a>
  </b></p>

</div>

## Why aiplug

Integrating multiple AI vendors usually means pulling in dozens of heavy SDKs, reconciling divergent streaming formats, and writing fragile failover code. `aiplug` gives your application one lightweight, lazy-loaded TypeScript transport layer with a single runtime dependency (`yaml`), native wire adapters for major non-OpenAI APIs, and an optional local `/v1` HTTP gateway.

* **430+ official providers, one interface:** Native wire adapters for Anthropic, Google Gemini, Amazon Bedrock (SigV4 Converse), Ollama, MiniMax, and OpenAI, plus 430+ official OpenAI-compatible endpoints (829 registered routes with aliases).
* **Clean, official endpoints only:** Strictly targets documented vendor APIs and local runtimes, with zero browser-cookie scrapers or unofficial session wrappers.
* **Normalised streaming & failover:** Unified `stream()` and `streamText()` async iterators, middleware hooks (`client.use()`), and multi-provider `AIPlug.fallback()` chains.
* **Security-hardened by default:** Automatic secret redaction in error traces, loopback-only HTTP server with cross-origin CSRF protection, and built-in zero-network `mock` transport for deterministic CI tests.

## Installation

```bash
npm install aiplug
```

Requires Node.js `>=18.17.0`.

## Quick Start (TypeScript / ESM SDK)

### Single Provider & Streaming

```ts
import { AIPlug } from 'aiplug';

const client = AIPlug.fromModel('anthropic/claude-sonnet-4-5', {
  apiKey: process.env.ANTHROPIC_API_KEY
});

const reply = await client.chat({
  messages: [{ role: 'user', content: 'Summarise aiplug in one sentence.' }]
});
console.log(reply.message.content);

// Stream text deltas uniformly across SSE, NDJSON, and Bedrock EventStream
for await (const delta of client.streamText({
  messages: [{ role: 'user', content: 'List three benefits of static documentation.' }]
})) {
  process.stdout.write(delta);
}
```

### Automatic Multi-Provider Failover

Route requests across providers automatically on `429` rate limits, timeouts, or upstream outages:

```ts
import { AIPlug } from 'aiplug';

const resilient = AIPlug.fallback(
  [
    { transport: 'openai', model: 'gpt-4o-mini', apiKey: process.env.OPENAI_API_KEY },
    { transport: 'groq', model: 'llama-3.3-70b-versatile', apiKey: process.env.GROQ_API_KEY },
    { transport: 'ollama', model: 'llama3.2' }
  ],
  {
    onFailover: (from, to, err) => console.warn(`Failover ${from} -> ${to}: ${err.message}`)
  }
);

const res = await resilient.chat({
  messages: [{ role: 'user', content: 'Hello from a resilient chain.' }]
});
```

### Provider Introspection & Environment Detection

Query the bundled catalogue or probe available local runtimes (`Ollama`, `LM Studio`, `vLLM`, `llama.cpp`) and environment keys without ever exposing raw credentials:

```ts
import { AIPlug } from 'aiplug';

const matches = AIPlug.searchProviders('gemini');
const schema = AIPlug.configSchema('anthropic');
const report = await AIPlug.detect();
```

## CLI & Local OpenAI-Compatible Gateway

Manage transports and expose a loopback-bound OpenAI-compatible HTTP gateway at `http://127.0.0.1:3711/v1`:

```bash
npx aiplug init
npx aiplug transport add anthropic
npx aiplug transport use anthropic
npx aiplug serve
```

Point any OpenAI SDK or tool at the local gateway and switch underlying providers without touching application code:

```ts
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'http://127.0.0.1:3711/v1',
  apiKey: 'local'
});
```

Supported gateway endpoints include `/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`, `/v1/images/generations`, `/v1/audio/speech`, `/v1/audio/transcriptions`, `/v1/models`, `/v1/providers`, and `/healthz`.

## Provider Coverage

`aiplug` maintains **434 official cloud and local providers** (plus `mock` and `fallback` virtual transports) across 14 categories, including Frontier Labs, API Gateways, GPU Clouds, Enterprise & Sovereign Clouds, Local Runtimes, Search, Audio, Image/Video, and Embeddings.

See [PROVIDERS.md](https://github.com/docmd-io/aiplug/blob/main/PROVIDERS.md) for the complete directory.

**[Read the full aiplug documentation →](https://docs.docmd.io/aiplug/)**

## Sponsoring & Official Provider Integrations

`aiplug` powers BYOK and local AI model routing inside [docmd](https://github.com/docmd-io/docmd) and standalone developer tools. AI infrastructure vendors and model providers interested in featured native adapters, verified integration testing, or ecosystem sponsorship can support development via [GitHub Sponsors](https://github.com/sponsors/docmd-io) or open a provider integration issue.

## Ecosystem

`aiplug` is an independent library maintained within the [docmd](https://github.com/docmd-io/docmd) ecosystem.

## Licence

MIT Licence. See [LICENSE](https://github.com/docmd-io/aiplug/blob/main/LICENSE) for details.
