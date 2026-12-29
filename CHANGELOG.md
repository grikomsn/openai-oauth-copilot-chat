# Changelog

## 1.3.1

### Patch Changes

- 86ba5d6: Point repository, support, and documentation links at the new `copilot-chat-userland/codex-bridge` home. The Marketplace extension ID is unchanged.

## 1.3.0

### Minor Changes

- 577967d: Add a stream idle timeout and harden request encoding
  
  - New `openaiCodex.streamIdleTimeoutSeconds` setting (default 120) aborts a streaming response that stops sending data, in addition to the total request timeout.
  - Request bodies, tool arguments, and tool outputs no longer carry lone UTF-16 surrogates, which some upstreams reject as invalid JSON.
  - The model picker shows the cached-input price next to input and output prices when it is known.
  
  Shared provider plumbing now comes from the copilot-chat-kit submodule, so fixes land in every Copilot Chat provider extension at once.

### Patch Changes

- e2ed743: Resync OpenAI published pricing with the models.dev catalog.
- 533b7b8: Update the bundled `jose` dependency to 6.3.1.

## 1.2.5

### Patch Changes

- 06987e6: Stabilize reasoning segment identity so thinking stays in one bubble

  The chat renderer assigns fallback ids and timing to id-less thinking
  parts as they render; the next delta then reads as a different reasoning
  run and the model stops merging, splitting one reasoning stream into a
  bubble per delta ("thinking cut off"). Reporters now send a stable
  request-scoped segment id on every thinking part, keeping all deltas of
  a segment mergeable for the whole stream.

## 1.2.4

### Patch Changes

- 51dc211: Keep streamed reasoning in one thinking bubble when usage arrives mid-stream

  Copilot Chat merges a provider's thinking deltas only while the previous
  reported part is also thinking, so interleaved usage data parts split
  reasoning into one "Thought" bubble per delta and made long reasoning
  appear cut off. Usage data parts are now held back while a thinking
  segment is open and flushed when the segment closes.

## 1.2.3

### Patch Changes

- f3edd23: Bump the pinned Codex client version to 0.166.0 for model discovery requests.

## 1.2.2

### Patch Changes

- 775428c: Count tool results, tool arguments, thinking, and image inputs when budgeting Copilot Chat context, and explain how to recover from context-window errors.

## 1.2.1

### Patch Changes

- 1c6deee: Map aborted requests to a friendly "Request cancelled or timed out" message in
  shared error formatting instead of surfacing the raw AbortError text.

## 1.2.0

### Minor Changes

- d0c0b04: Add ChatGPT plan connections with named app registrations and per-app limits managed in ChatGPT settings. Preserve legacy connections while adding validated OAuth identity, account-specific public API models, namespaced Copilot tools, safe quota errors, rotating-session refresh coordination, and optional request compression.

## 1.1.1

### Patch Changes

- ed62577: Restore reasoning-effort controls for Codex models in VS Code Insiders Copilot SDK sessions by publishing the standard reasoningEffort schema property. Keep speed configuration separate and continue accepting legacy combined request values.

## 1.1.0

### Minor Changes

- 38f3f6a: Simplify Codex Bridge auth setup

  The native **Add Models → Codex Bridge** flow now fully works out of the box: it prompts for a group name and profile ID (prefilled) and creates the entry.

  - **Codex Bridge: Add Provider Entry** (`openaiCodex.configureEntry`) provisions the entry group immediately with the typed profile, then runs ChatGPT sign-in only when that profile has no session — the entry appears in Manage Language Models even before signing in, and lists no models until then.
  - **Codex Bridge: Add ChatGPT Account** now also provisions the matching entry after sign-in instead of ending with manual instructions.
  - Signing into an already-signed-in profile no longer prompts to replace; it just activates that profile.
  - **Adding an entry natively (Add Models → Codex Bridge) now offers to sign in** when the profile has no session yet, and every sign-in command (browser, manual, CLI import) provisions the matching entry automatically when none exists yet — no more pairing the two commands manually.
  - Repeated offers are debounced, and deliberately removed entries are never resurrected by sign-ins they were removed for.

## 1.0.0

### Major Changes

- 75086bb: Fix parallel Responses tool identity, reasoning boundaries, fragmented SSE, and incomplete-stream errors. Retain cancellation and deadlines through body consumption. Discover valid OAuth sessions directly from SecretStorage and reconcile them with minimal observation history.

  All model IDs include the profile, including default. Reselect models after upgrading; older single-account session and usage formats are not loaded.

## 0.11.4

### Patch Changes

- 99ccd30: Request the Codex model directory with client version 0.160.0, matching the latest Codex release, and document the gpt-6.1-sol fallback rate.

## 0.11.3

### Patch Changes

- 096f41d: Add GPT-6.1 Sol fallback pricing and refresh the Codex model-directory client version.

## 0.11.2

### Patch Changes

- f5e25f8: Add GPT-6 Sol ($2 / $0.20 cached / $10 out per 1M tokens) and GPT-6 Luna ($0.10 / $0.01 / $0.50) to the checked-in pricing fallback for when the live directory and models.dev enrichment have no cost, and refresh the pinned Codex client version to 0.158.0.

## 0.11.1

### Patch Changes

- 8a46c28: Restore picker access to Fast mode on models with selectable context windows by pairing each reasoning effort with a Fast choice.

## 0.11.0

### Minor Changes

- 989b769: Adds a Context Window picker control (Auto, 64K, 128K, 200K, Maximum) that caps how much conversation history each Codex request sends, clamped to the model's registered input limit.

### Patch Changes

- 989b769: Fix Auto context size being interpreted as zero input tokens by VS Code, collapsing the context indicator to the output reserve and triggering premature compaction.
- 989b769: Reserves a minimum 8,192-token output budget when advertising model limits, so models whose auto-compact session budget fills the effective context window no longer show a zero-token output budget in the model picker.
- 989b769: Add the latest flagship and coding-tuned OpenAI models (including `gpt-6-astra`) to the checked-in pricing fallback and bump the pinned Codex client version to the latest release.

## 0.10.6

### Patch Changes

- 2d1ee8c: Register model-specific OpenAI token pricing and relative cost tiers with VS Code.

## 0.10.5

### Patch Changes

- fa3c551: Recover final Responses API text when deltas are missing and retry transient inference connection failures before a response is received.

## 0.10.4

### Patch Changes

- 6a99adc: Refresh the live Codex model catalog with the latest client version.

## 0.10.3

### Patch Changes

- e43ccf5: Clarify that profile selection controls usage and management, and offer the VS Code chat model picker to switch the account used for inference.

## 0.10.2

### Patch Changes

- 4b02c13: Add an optional Codex model-catalog client version setting.

## 0.10.1

### Patch Changes

- 403427d: Restore the selected profile for usage and management after restart, clarify that native model entries retain their own account routing, and keep legacy default entries valid.

## 0.10.0

### Minor Changes

- b3b0c21: Add native named Codex Bridge provider entries with isolated ChatGPT OAuth profiles, model catalogs, refreshes, and usage state.

## 0.9.0

### Minor Changes

- 48b7243: Add an explicit model refresh command, initialize the usage indicator consistently, and redact account identity from diagnostics.

### Patch Changes

- 48b7243: Enrich the authoritative live Codex model directory with a persisted, stale-while-revalidate models.dev metadata snapshot.
- 48b7243: Default ordered reasoning controls to High when supported while retaining the live model's supported levels.

## 0.8.0

### Minor Changes

- d735745: Add configurable caching for the live Codex model catalog, with last-known-good model metadata retained when refreshes fail.

## 0.7.0

### Minor Changes

- 7969ef9: Add opt-in native image generation through the Codex Responses provider, including streamed image output in Copilot Chat.

## 0.6.0

### Minor Changes

- 656cb92: Add an opt-in Web Search toggle beside the model reasoning controls and forward hosted Responses API search annotations to Copilot.

## 0.5.2

### Patch Changes

- 874d062: Harden Codex reset-credit requests with originator and account routing, and prevent non-available credits from being redeemable.

## 0.5.1

### Patch Changes

- 4a67635: Show available Codex banked reset credits with expiry details and require explicit confirmation before redeeming a selected reset.

## 0.5.0

### Minor Changes

- edea3d0: Discover models from the signed-in account's live Codex catalog using the latest stable Codex release version, prettify catalog display labels without changing product names, use its requestable reasoning efforts and defaults without a local allowlist, exclude the internal-only `ultra` delegation level, expose native per-model Speed Mode controls without duplicate Fast entries, honor live capability metadata and effective context limits, retain legacy workspace speed and reasoning settings as compatibility fallbacks, and reuse eligible prompt prefixes while reporting cache read/write token usage.

## 0.4.1

### Patch Changes

- Refresh the Codex model picker metadata to match the current upstream catalog, including the visible GPT-5.6 family, corrected 272K context windows, and updated GPT-5.2 reasoning options.

## 0.4.0

### Minor Changes

- d936863: Identify requests as Codex Bridge, require OAuth callback state validation, clarify CLI credential import, and update the extension's visible product name.

## 0.3.1

### Patch Changes

- Keep separate Codex reasoning summaries in distinct Copilot Chat thinking blocks.

## 0.3.0

- Normalize Codex Responses token usage for Copilot Chat context-window accounting
- Add a persisted status-bar indicator for ChatGPT Codex quota windows and inference tokens
- Add a detailed usage picker with reset times, last-request tokens, and device-local totals

## 0.2.0

- Per-model Normal/Fast speed mode and supported reasoning-effort combinations in one Copilot Chat picker

## 0.1.0

- Initial OpenAI Codex language model provider for GitHub Copilot Chat
- ChatGPT OAuth with browser, manual, refresh, and Codex CLI import flows
- Streaming text, reasoning summaries, images, tools, usage metadata, diagnostics, and connection testing
