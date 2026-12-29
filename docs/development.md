# Development and releases

## Architecture

The extension is organized around responsibility-based modules:

- `auth/auth.ts` performs PKCE authorization, refresh, local callback handling, and secure-session persistence.
- `provider.ts` is the VS Code language-model provider facade; conversion and response projection live in `provider/`.
- `transport/` owns authenticated HTTP requests, protocol identity, and incremental Responses API parsing.
- `tools/` distinguishes caller-executed VS Code tools from server-executed OpenAI hosted tools.

The following implementations have focused colocated `node:test` coverage in `src/`:

| Area | Implementation | Tests |
| --- | --- | --- |
| Model catalog | [`catalog.ts`](../src/models/catalog.ts) | [`catalog.test.ts`](../src/models/catalog.test.ts) |
| Model options | [`options.ts`](../src/models/options.ts) | [`options.test.ts`](../src/models/options.test.ts) |
| OAuth | [`auth.ts`](../src/auth/auth.ts) | [`auth.test.ts`](../src/auth/auth.test.ts) |
| ChatGPT plan auth | [`direct.ts`](../src/auth/direct.ts) | [`direct.test.ts`](../src/auth/direct.test.ts) |
| Public API catalog | [`direct-catalog.ts`](../src/models/direct-catalog.ts) | [`direct-catalog.test.ts`](../src/models/direct-catalog.test.ts) |
| Direct-plan tools/history | [`direct-request.ts`](../src/provider/direct-request.ts) | [`direct-request.test.ts`](../src/provider/direct-request.test.ts) |
| Prompt cache | [`prompt-cache.ts`](../src/features/prompt-cache.ts) | [`prompt-cache.test.ts`](../src/features/prompt-cache.test.ts) |
| Protocol identity | [`protocol.ts`](../src/transport/protocol.ts) | [`protocol.test.ts`](../src/transport/protocol.test.ts) |
| Responses streaming | [`responses.ts`](../src/transport/responses.ts) | [`responses.test.ts`](../src/transport/responses.test.ts) |
| Usage domain | [`domain.ts`](../src/usage/domain.ts) | [`domain.test.ts`](../src/usage/domain.test.ts) |
| Usage presentation | [`presentation.ts`](../src/usage/presentation.ts) | [`presentation.test.ts`](../src/usage/presentation.test.ts) |

The VS Code integration entry points remain [`extension.ts`](../src/extension.ts)
and [`provider.ts`](../src/provider.ts); their behavior is exercised through the
Extension Development Host because both depend on the VS Code runtime.

The legacy ChatGPT Codex endpoint requires a bearer token plus the ChatGPT account ID extracted from OAuth JWT claims. Direct-plan credentials instead route to the public API and do not use that account header or private usage/reset endpoints. Both modes use `store: false` and send full supplied history by default. The provider derives a privacy-safe `prompt_cache_key` and matching cache-affinity `session-id` from the model, tools, instructions, and first user message, so both remain stable across normal chat turns, agent tool loops, and retries without storing prompt text locally. Each stateless request receives a fresh `thread-id`. See [the manual test guide](chatgpt-plan-testing.md) for the new connection workflow.

Shared protocol constants live in [`src/transport/protocol.ts`](../src/transport/protocol.ts). OAuth and inference requests must use the extension originator and user agent defined there; do not identify requests as the official Codex CLI or OpenAI VS Code extension. The OAuth client and ChatGPT backend are undocumented integration surfaces and may change without notice.

## Local workflow

```sh
npm run compile
npm test
npm run watch
npm run package
```

The checked-in Codex client version is updated manually from the official Codex
releases API. When a new release is needed, run `npm run update-codex-version`,
review the source diff, and then run the normal checks. Compilation and watch mode
do not contact GitHub.

For local debugging, open this folder in VS Code and run **Run Codex Bridge Extension** from the Run and Debug view (or press F5) to launch an Extension Development Host. Authentication and live connection testing must be performed in that host.

Install a local build with:

```bash
code --install-extension openai-oauth-copilot-chat-<version>.vsix --force
```

## Shared kit

`src/kit/` is the
[copilot-chat-kit](https://github.com/copilot-chat-userland/kit) git submodule
shared by every Copilot Chat provider extension, so a fresh clone needs
`git clone --recurse-submodules` or `git submodule update --init`.
[Developing an extension](https://github.com/copilot-chat-userland/kit/blob/main/docs/extension-development.md#shared-kit)
covers bumping the kit and what belongs there instead of in this repository.

## Release workflow

User-visible changes include a Changeset:

```bash
npm run changeset
```

Merging the version pull request publishes `grikomsn.openai-oauth-copilot-chat` to the Visual Studio Marketplace and attaches the VSIX to a GitHub release. [Release workflow](https://github.com/copilot-chat-userland/kit/blob/main/docs/extension-development.md#release-workflow) covers the shared pipeline and what the package contains.

## Native contract checks

After `npm run compile`, launch VS Code with this repository as the extension development path and `test/native/index.js` as the extension tests path. These checks use real VS Code response constructors with injected synthetic credentials and HTTP responses. They cover parallel calls, credential routing, and failure paths without accessing live accounts. Live chat and account checks remain separate.
