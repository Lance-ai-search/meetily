# Cloud Transcription provider

## Problem Statement

Meetily's transcription runs entirely on the user's device. Local Transcription works but demands real GPU/CPU compute, downloads multi-hundred-megabyte models, and caps accuracy at what local Whisper/Parakeet can deliver. Users who want higher accuracy — or whose machines can't spare the compute for a long meeting — have no alternative: there is no way to Transcribe speech using a cloud model. The app forces local-only transcription, and there is no path to the `Fun-ASR-Nano` speech model hosted on the company Cloud ASR Gateway.

## Solution

Add Cloud Transcription as a selectable Transcription Provider alongside the existing Local Transcription providers (localWhisper, parakeet). A meeting recorded with the cloud provider selected sends Rolling Batches of Speech Segments to the Cloud ASR Gateway, which returns text. The privacy posture is preserved: Local Transcription remains fully available and unchanged; Cloud Transcription is an opt-in selection whose gateway URL and the fact that audio leaves the device are visible in settings. Users who want local-only keep the experience they have.

## User Stories

1. As a meeting participant, I want to choose a cloud-based transcription model, so that I get higher accuracy than my local hardware can deliver.
2. As a laptop user, I want to transcribe via the cloud, so that my machine isn't pinned at full GPU/CPU for an hour-long meeting.
3. As a privacy-conscious user, I want Local Transcription to remain the default and fully functional, so that I can keep all audio on-device.
4. As a privacy-conscious user, I want Cloud Transcription to be a deliberate selection (not the silent default), so that I never unknowingly send meeting audio off my device.
5. As a user selecting Cloud Transcription, I want to see the gateway URL my audio will be sent to, so that I can confirm where my audio is going.
6. As a user selecting Cloud Transcription, I want to enter my own API key, so that access is tied to my account and not baked into the app binary.
7. As a user selecting Cloud Transcription, I want to pick the model from a list the gateway actually offers, so that I don't configure a model that doesn't exist.
8. As a user mid-meeting, I want to see transcript text appear during the meeting (not only at the end), so that I can follow along live.
9. As a user mid-meeting, I accept that cloud text arrives in batches every few seconds rather than word-by-word, so that I understand the latency trade-off of cloud transcription.
10. As a user mid-meeting, I want the recording to continue capturing audio locally even when cloud transcription is slow or failing, so that I never lose the meeting audio.
11. As a user whose network drops mid-meeting, I want the app to retry sending a Rolling Batch before giving up, so that a transient blip doesn't cost me a chunk of transcript.
12. As a user whose cloud transcription permanently fails for a batch, I want to be notified (not silently dropped), so that I know a piece of the meeting wasn't transcribed.
13. As a user, I want each Transcript Segment to carry accurate timing, so that the transcript aligns with the recording.
14. As a user, I want the cloud provider to ignore confidence-threshold filtering that would silently drop valid text, so that cloud results aren't accidentally discarded.
15. As a user switching providers between meetings, I want my choice to persist across restarts, so that I don't have to reconfigure each time.
16. As a user, I want Cloud Transcription to use the same `transcript-update` event the frontend already consumes, so that transcript display behaves consistently regardless of provider.
17. As a user, I want the recorded audio file on disk to be unaffected by my provider choice, so that the recording is always available for re-transcription or export.
18. As a user re-transcribing an imported file, I want Cloud Transcription available there too, so that I can re-transcribe old recordings with the cloud model (where applicable).
19. As a user on Windows, I want Cloud Transcription to work without a GPU, so that I'm not gated on CUDA/Vulkan setup.
20. As a user on macOS, I want Cloud Transcription to work without Metal, so that I'm not gated on Apple Silicon GPU support.
21. As a user, I want Cloud Transcription to stop cleanly when recording stops, so that no in-flight batches leak after the session ends.
22. As a user, I want Cloud Transcription to not run Local Transcription in parallel, so that my machine isn't doing double work.
23. As a user re-opening a completed meeting, I want the persisted transcript to be identical whether it was produced locally or via cloud, so that the storage format is provider-agnostic.
24. As a user, I want the language hint I set to be passed to the cloud model, so that transcription respects my language preference.
25. As a user behind a corporate proxy, I want the gateway request to respect standard HTTPS, so that it traverses normal corporate networking.

## Implementation Decisions

- **Provider, not replacement.** Cloud Transcription is added as a new Transcription Provider rather than replacing Local Transcription. This preserves the privacy posture and avoids deleting working local code paths. (ADR-0001.)

- **New TranscriptionProvider implementation.** A new `TranscriptionProvider` impl (parallel to `WhisperProvider` and `ParakeetProvider`) wraps calls to the Cloud ASR Gateway. The worker dispatch seam already exists — `TranscriptionEngine::Provider(provider) => provider.transcribe(...)` — so the worker, pipeline, and emit path require no structural change. _However_, the engine-construction path that would produce a `TranscriptionEngine::Provider(_)` does not currently exist: today no provider-selection match constructs a `Provider(_)` variant. Wiring the new provider into construction is a required change (see "Provider registration string" below).

- **Provider registration string.** Registered as `"cloudAsr"`. The provider-selection match in `get_or_init_transcription_engine` gains a `"cloudAsr"` arm that constructs the cloud provider from the saved `TranscriptConfig` and returns `TranscriptionEngine::Provider(...)`. The validation path `validate_transcription_model_ready` _also_ needs a `"cloudAsr"` arm: its current `other =>` branch rejects any provider string other than `localWhisper`/`parakeet` with a "not supported for local transcription" error, so without this arm a cloud selection is rejected before recording can start. (Note: the existing `localWhisper | _` wildcard arm in `get_or_init_transcription_engine` would otherwise silently route `cloudAsr` into the Whisper path and attempt to load a local model — the new arm must precede the wildcard.)

- **Gateway contract.** OpenAI-compatible `multipart/form-data` `POST /audio/transcriptions`, with a required binary `file` field and an optional `model` field. Single-model gateway auto-routes to `Fun-ASR-Nano`. Response is JSON, expected `{"text": "..."}`. No streaming/WebSocket endpoint exists; transcription is strictly request/response.

- **Audio format.** Speech Segments arrive at the provider boundary as 16 kHz mono f32 PCM (produced by VAD). The provider encodes each Rolling Batch's samples to a 16 kHz mono WAV and sends it as the multipart `file`. No resampling is required — the input is already at the target rate. (The exact format the gateway accepts is an implementation-time verification item; see Out of Scope.)

- **Rolling Batch accumulation.** Cloud transcription accumulates Speech Segments into a Rolling Batch on a time basis (~6 s initial), then sends one HTTP request per batch. This reuses the existing per-segment emit model: each completed batch emits a `transcript-update`, so the frontend sees near-live text during the meeting. The batch boundary is time-based; segment count within a batch varies.

- **Confidence handling.** The cloud response carries no confidence field. The provider sets `TranscriptResult.confidence = None`, which the worker's existing threshold logic treats as "accept" (`map_or(true, ...)`). This mirrors the Parakeet path and prevents valid cloud text from being silently dropped by the 0.3 threshold.

- **Partial flag.** `TranscriptResult.is_partial` is set false for cloud results, since each Rolling Batch is a finalized, returned transcript (not an incremental word stream). The per-batch text is emitted as-is.

- **Failure handling.** On network error, HTTP non-2xx, or timeout, the provider retries with backoff up to a bounded limit; beyond the limit the batch is dropped and a `transcription-error` event is emitted (existing event channel). The recording continues capturing audio regardless — failure never affects the recording path.

- **No local fallback by default.** When Cloud Transcription is selected, Local Transcription does not run in parallel. There is no automatic degrade-to-local on failure (a local model may not be loaded). Degrade-to-local is an optional runtime enhancement gated on a ready local model, not part of the initial build.

- **Display during a batch.** While a Rolling Batch is in flight (before the cloud returns), the frontend shows no new subtitle for that batch. There is no optimistic local-then-replace display, because that would require Local Transcription to run in parallel, which is explicitly out of scope.

- **Configuration storage.** Cloud settings reuse the existing DB-backed `TranscriptConfig { provider, model, api_key }`. `provider = "cloudAsr"`. `api_key` holds the gateway bearer token. `model` defaults to `Fun-ASR-Nano` and is selectable in the UI.

- **Gateway URL.** The Cloud ASR Gateway base URL defaults to the company LLM Gateway's `/v1` endpoint (the deployed instance hosting `Fun-ASR-Nano`). The default host and a per-deployment API key are resolved from a local environment/config file (an `env.md`-style file, gitignored — never committed), so a checkout carries no embedded secret. The URL remains overridable in an advanced-settings field, so an informed user can confirm/change where audio is sent. It is not hardcoded into the binary without escape hatch, and the secret is never baked into the binary.

- **Model dropdown population.** The model selector calls `GET /v1/models` on the gateway and populates the dropdown from the returned list. The key is scoped to `llm_api_routes`; `/v1/models` is accessible, `/v1/model/info` is not (403).

- **UI surface.** A new cloud provider entry is added to the transcription settings provider dropdown, registered as `"cloudAsr"`. (There is no pre-existing commented-out cloud entry to re-enable; it is added fresh.) Selecting it reveals the API key field, model dropdown, and an advanced gateway-URL field. No opt-in confirmation dialog is required (by decision); the visible gateway URL and the explicit provider selection serve as informed consent.

- **Language hint.** The in-memory language preference is passed to the cloud `transcribe` call as the `language` argument, matching the existing provider signature. (Note: the existing language preference is in-memory only and not persisted; that pre-existing limitation is out of scope for this work.)

- **Recording independence.** The on-disk recording (AAC/MP4, 48 kHz mono) is produced by the existing `IncrementalAudioSaver` and is unaffected by provider choice. Cloud transcription operates on in-memory Speech Segments, not on the recording file.

## Testing Decisions

- **What makes a good test here.** Tests assert external behavior at provider boundaries — not implementation details like HTTP library choice or batch internals. A good test proves that given a set of Speech Segments, the cloud provider produces the correct `TranscriptResult` and the worker emits the correct `transcript-update`; it should not assert on reqwest internals or exact multipart byte layout.

- **Primary seam — the `TranscriptionProvider` trait.** The single, highest existing seam. The cloud provider is tested by exercising it through the trait, exactly as the worker does (`worker.rs:524`). No new test seam is introduced: the pipeline, worker, and emit path are unchanged and therefore need no new tests.

- **Trait behavior via a local fake provider.** Because the codebase has no HTTP mock library (no mockito/wiremock/httpmock), the cloud provider's Rolling-Batch accumulation, `confidence = None`, and `is_partial = false` behavior is verified with a `FakeCloudProvider` that implements `TranscriptionProvider` and returns canned text without touching the network. This reuses the existing `#[cfg(test)]` unit-test convention already used across 37 files (e.g., the `WhisperProvider`/`ParakeetProvider` modules' test patterns). No new test dependency is introduced.

- **Modules under test.** The new cloud provider module and its integration with the worker's `Provider(_)` dispatch branch. Provider-selection wiring is covered by an engine-construction test using a fake provider, asserting that a `cloudAsr` config produces a `TranscriptionEngine::Provider(_)` (not a Whisper fallback) and that `validate_transcription_model_ready` accepts a `cloudAsr` config rather than rejecting it via the unknown-provider branch.

- **Out of automated testing — real HTTP round-trip.** The actual call to the Cloud ASR Gateway (multipart upload, response parsing, format acceptance) is verified at implementation time using a synthetic test audio clip (see Out of Scope), not by an automated test. This is because the gateway response schema is undeclared and the codebase lacks HTTP mocking; a brittle mock of an undocumented contract would test assumptions, not behavior.

- **Prior art.** Existing `#[cfg(test)]` modules in `frontend/src-tauri/src/audio/transcription/` and sibling audio modules define the style (pure-Rust unit tests under `cfg(test)`, no network). The frontend has no test files today; no frontend test infrastructure is introduced by this spec.

## Out of Scope

- **Replacing Local Transcription.** Local Whisper/Parakeet remain fully supported and unchanged. (See ADR-0001.)
- **Running Local Transcription in parallel with Cloud.** Cloud mode does not run the local engine. Optimistic local-then-cloud display is therefore not built.
- **Automatic degrade-to-local on cloud failure.** Not in the initial build; optional enhancement gated on a ready local model.
- **True streaming transcription.** The gateway has no streaming/WebSocket endpoint; not possible against this contract.
- **Real HTTP round-trip / format verification.** Confirming the exact audio format the gateway accepts is an implementation-time verification item (a one-off synthetic-audio probe), not part of this spec's automated tests.
- **Rate-limit handling beyond backoff retry.** The gateway advertises no rate-limit headers; the build uses bounded backoff retry and does not implement adaptive throttling based on discovered limits.
- **Persisting the language preference.** The existing in-memory-only language preference limitation is pre-existing and not addressed here.
- **Re-transcription of imported files via cloud.** The import/retranscription batch path is separate from the live recording path; cloud support there is noted as a user want but is not part of the initial build.
- **Cloud summarization or other LLM features.** This spec concerns transcription only.

## Further Notes

- **Glossary terms used:** Transcription, Transcription Provider, Local Transcription, Cloud Transcription, Speech Segment, Transcript Segment, Rolling Batch, Cloud ASR Gateway, Fun-ASR-Nano. See `CONTEXT.md`.
- **Governance:** This spec respects ADR-0001 (cloud provider alongside local, not a replacement). Any future change contradicting ADR-0001 should be flagged explicitly.
- **Issue tracker:** Published as a GitHub issue in this repo, labelled `ready-for-agent`. See `docs/agents/issue-tracker.md`.
- **Implementation-time prerequisites:** `gh` is installed and authenticated. The `Fun-ASR-Nano` model is the only model deployed at the gateway; the model dropdown will surface just this one entry until more are deployed.
- **Network posture:** The gateway is the company LLM Gateway's `/v1` OpenAI-compatible endpoint (internal `*.volkswagen-cea.com` host, resolved from local config); it enforces HSTS, so requests are standard HTTPS with a bearer token. The API key is stored in the local SQLite DB via the existing `SettingsRepository`, consistent with how `localWhisper`/`parakeet` configs are already persisted. (Local config — host + key — lives in a gitignored `env.md`-style file and is never committed.)
