# Meetily

A privacy-first AI meeting assistant. Captures, transcribes, and summarizes meetings, with transcription available both locally and via a cloud gateway.

## Language

**Transcription**:
Converting captured meeting audio into text.
_Avoid_: speech-to-text, STT (use only when contrasting with the local engine)

**Transcription Provider**:
A pluggable backend that performs Transcription. Selected by a provider string in TranscriptConfig.
_Avoid_: engine, backend (use only when referring to the loaded runtime object)

**Local Transcription**:
Transcription performed entirely on the user's device; no audio leaves the machine.
_Avoid_: offline transcription, on-device transcription

**Cloud Transcription**:
Transcription performed by sending audio to a remote gateway; audio leaves the device.
_Avoid_: remote transcription, online transcription

**Speech Segment**:
A contiguous run of detected speech bounded by silence, produced by Voice Activity Detection. The unit of audio handed to a Transcription Provider.
_Avoid_: chunk, utterance (use only for the raw audio buffer)

**Transcript Segment**:
A piece of finalized transcription text persisted to `transcripts.json`.
_Avoid_: subtitle, caption (use only for display rendering)

**Rolling Batch**:
A time-based accumulation of Speech Segments (~6s) sent to the Cloud ASR Gateway in a single HTTP request. The unit of a cloud transcription call.
_Avoid_: batch (ambiguous with whole-meeting upload), chunk

**Cloud ASR Gateway**:
The remote endpoint hosting the `Fun-ASR-Nano` model and accepting audio for Transcription.
_Avoid_: server, service, API (use only when referring to the HTTP contract)

**Fun-ASR-Nano**:
The single speech-recognition model deployed at the Cloud ASR Gateway.
_Avoid_: the model (ambiguous with local Whisper models)

**Fallback to Local**:
Optional runtime behavior where, on cloud failure or timeout, transcription degrades to the Local Transcription provider. Gated on whether a local model is ready.
_Avoid_: fallback (without qualifier), downgrade

## Open Questions

- **Audio format for Cloud Transcription**: the format/sample-rate the Cloud ASR Gateway requires is not declared in its contract. It is an implementation-time verification item, not a settled domain fact.
- **Optimistic Display was considered** (show local text while cloud is in flight) but rejected: it would require Local Transcription to run in parallel with Cloud, doubling compute. Cloud mode does not run Local in parallel; during a Rolling Batch the frontend shows no subtitle until the cloud result returns.
