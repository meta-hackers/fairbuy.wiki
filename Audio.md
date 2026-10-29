# Audio: Speech-to-Text and Text-to-Speech

> **Optional supporting scope.** This technical exploration is not required by the current [Ask → Configure → Discover ↔ Learn → Buy flow](Guided-Shopping-UX). See [Reference and Backlog](Reference-and-Backlog).

> Proposed options, not deployed integrations. Speech processing runs on the service side, not in the browser. The PWA only records audio and plays responses. Provider access, prices, credits, and terms must be confirmed before implementation.

## Experience we want

The user records a short shopping request. The backend transcribes it, lets the user review the text, and passes it through the normal comparison flow. Optionally, a concise spoken summary accompanies the written results. Text input and readable results remain available if audio fails.

`PWA recording -> NestJS -> STT service -> reviewed text -> shopping assistant`

`Assistant summary -> NestJS -> TTS service -> audio playback in the PWA`

Start with recorded clips, not a realtime voice conversation. Keep the STT and TTS provider interfaces separate so either can be replaced without changing shopping logic.

## Speech-to-text: two options

| | Modal + Whisper/faster-whisper | ElevenLabs Scribe |
|---|---|---|
| What it is | Hosting for our own Python transcription service | Managed transcription API |
| Deployment | Package the model and expose a protected endpoint on Modal | Call the API from NestJS using a server-side key |
| Compute | CPU or GPU, selected after measurement | Managed by ElevenLabs |
| Engineering effort | Model loading, deployment, scaling and monitoring are ours | Less infrastructure to maintain |
| Costs | Compute usage, including relevant startup/idle time; credits may offset usage | Metered audio transcription under account terms |
| Main tradeoff | More control, but cold starts and model loading need attention | Fast integration, but external API dependency and usage charges |

### Option A: Modal

Modal can host Whisper or faster-whisper as a Python service. NestJS sends the recording to a protected endpoint and receives the transcript. Cache model weights in persistent storage where appropriate and measure cold-start latency before deciding whether to keep workers warm, which can add costs.

For low traffic, benchmark a small multilingual model with CPU INT8 against a GPU configuration. Do not assume that GPU is always cheaper or that CPU meets the latency target. Modal's official Whisper example demonstrates feasibility, not the exact implementation we must use.

Hackathon sponsor credits are conditional on selection and activation. Modal is not unlimited free hosting; verify the balance and billing settings before deployment.

### Option B: ElevenLabs

ElevenLabs Scribe provides a ready-made STT API. NestJS uploads audio and receives text without our team hosting a model. For short recorded requests, start with the non-realtime transcription API.

At the time of checking, the public API pricing page displayed **$0.22 per audio hour for Scribe v2**, approximately **$0.0037 per audio minute**. This is an indicative listed rate, not a guaranteed quote or proof of a free entitlement; account, plan, minimums and current billing terms determine actual charges. Recheck before choosing.

### STT recommendation

- **Fastest integration:** ElevenLabs, if its account terms and budget are acceptable.
- **Use hackathon infrastructure credits and retain model control:** Modal + faster-whisper.
- Neither option should be presented as permanently free. Do not activate paid usage without approval.

## Text-to-speech options

| Option | Why consider it | Limitations |
|---|---|---|
| **Microsoft Edge online voices via `edge-tts`** | Attractive multilingual voices; no API key required by the community library; convenient for a low-cost prototype | Community integration with an online consumer service, not an official supported application API; no application SLA or guaranteed availability/quota |
| **ElevenLabs TTS** | Managed voice generation; can share a provider account with STT | Separate TTS usage charges, voice/model terms and quotas |
| **Azure AI Speech** | Official Microsoft service with supported APIs and documented commercial offering | Requires account configuration; any free allowance is limited and must be verified |
| **Self-hosted open-source TTS, such as Piper** | Can run on our server or a suitable compute service without a per-call vendor API charge | We manage compute and deployment; verify the current implementation and individual voice-model licenses and quality |

### Is Edge the best choice?

**For a budget-conscious demo, Edge is a reasonable first experiment, not an unconditional production recommendation.** A small Python adapter can generate audio through `edge-tts`, called by NestJS. This runs server-side without installing the Edge browser, but synthesis still happens through Microsoft's online service: it is not local or offline TTS.

The absence of an API key or per-call invoice from the library does not establish unlimited capacity, commercial permission, or a service guarantee. Verify applicable service terms, handle throttling and failures, and keep text-only fallback. Avoid promises of a permanently free production backend.

For a production service, prefer an official managed API such as Azure AI Speech or ElevenLabs, or a maintained self-hosted model with suitable licenses. Choose based on measured voice quality, language support, latency, reliability and actual cost.

## Minimal service design

- NestJS owns authentication, authorization, input limits and provider selection.
- Keep API keys and privileged credentials on the server, never in the PWA.
- For Modal, call a protected Python STT endpoint. For ElevenLabs, use its managed API. A separate lightweight Python adapter can support Edge TTS if selected.
- Restrict audio duration, upload size and accepted formats; validate uploaded content.
- Set timeouts, bounded retries, per-user rate limits and a spending cap or usage limits where supported.
- Delete temporary recordings after processing unless the user explicitly opts into retention. Review external providers' retention and data-use policies.
- Treat transcripts as user input, not as authorization to make purchases or contact sellers.
- Generate short spoken summaries rather than reading entire comparison tables. Keep URLs, detailed evidence and uncertainty visible in text; omit decorative emojis from spoken output.

## Initial scope

**MVP:** short recording, service-side transcription, editable transcript, optional spoken summary, and text fallback. No streaming conversation, wake word, voice cloning or automatic purchasing.

This page records alternatives, not a final provider decision. Benchmark Italian and English shopping requests, product names and numbers before selecting the STT/TTS pair.

## References

Checked on 26 October 2026:

- [Modal Whisper example](https://modal.com/docs/examples/batched_whisper)
- [Modal pricing](https://modal.com/pricing)
- [ElevenLabs API pricing](https://elevenlabs.io/pricing/api)
- [edge-tts project and documentation](https://github.com/rany2/edge-tts)
- [Azure AI Speech](https://azure.microsoft.com/products/ai-services/ai-speech)

See also [[Architecture]] and [[Product Proposal|Product-Proposal]].

## Detailed setup guide

See [[Modal Whisper Setup|Modal-Whisper-Setup]] for deployment, official Proxy Token authentication from Render, validation and troubleshooting.
