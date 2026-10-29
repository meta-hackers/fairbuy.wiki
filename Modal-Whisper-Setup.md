# Modal Whisper Setup: Render Authentication and Deployment

> **Optional supporting scope.** This technical exploration is not required by the current [Ask → Configure → Discover ↔ Learn → Buy flow](Guided-Shopping-UX). See [Reference and Backlog](Reference-and-Backlog).

> Implementation guide, not a deployed or tested service. Documentation checked on 26 October 2026. No credentials are included. Do not run deployment commands until the team has approved compute usage and verified credits/billing.

## 1. Target design

```mermaid
sequenceDiagram
    participant P as PWA on GitHub Pages
    participant R as NestJS on Render
    participant M as Modal proxy
    participant W as Whisper service
    P->>R: Audio upload + Supabase user access token
    R->>R: Verify user, upload limits and quota
    R->>M: HTTPS audio upload + Modal Proxy Token
    M->>M: Validate service credentials
    M->>W: Authenticated request
    W-->>R: Transcript and detected language
    R-->>P: Editable transcript
```

There are two independent authentication layers: **user identity** between PWA and Render, and **service identity** between Render and Modal. Never forward the user's Supabase token as the Modal credential or expose Modal credentials to the browser.

## 2. Authentication choice: official Modal Proxy Tokens

A bearer token is sufficient when using **Modal's official Proxy Token format**, rather than inventing an application secret. A Proxy Token consists of a Token ID and Token Secret. Modal accepts either:

```http
Modal-Key: <proxy-token-id>
Modal-Secret: <proxy-token-secret>
```

or a single combined header:

```http
Authorization: Bearer <proxy-token-id>.<proxy-token-secret>
```

The period between the two parts is required. This is not a Supabase JWT and not the Modal CLI deployment credential.

Enable `requires_proxy_auth=True` on the Web Function decorator. Web Functions are public by default without this flag. Modal then rejects unauthenticated requests at the proxy before they reach the handler. Do not deploy a public endpoint and rely on an obscure URL.

Use the two-header version in the Render example below. It avoids confusion with the user-facing Authorization header. A custom bearer-token validator in FastAPI is unnecessary for the initial design.

## 3. Prerequisites

1. Create or select the team's Modal workspace and confirm credit eligibility and billing limits. Hackathon credits are not guaranteed; confirm whether Whisper workloads qualify.
2. Use a local development environment with Python 3.11 or a version supported by the selected Modal SDK.
3. Install Modal in a dedicated environment and authenticate through its interactive setup:

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install modal
modal setup
```

4. Use a separate Modal environment for development if available. Use environment-scoped proxy tokens where workspace RBAC supports it; otherwise understand the workspace-wide exposure and keep the token restricted to trusted backend operators.
5. Pin tested dependency versions and model revisions before a repeatable release. The example below intentionally does not assert a tested package combination.

## 4. Minimal CPU service example

Create `modal_whisper.py` in a future dedicated audio-service directory. This example uses **faster-whisper**, a Whisper inference implementation, with a small multilingual model. It is a starting point for validation, not production-ready code. The module-level model loads once per container startup, not once per request; there can still be multiple containers over time.

```python
import modal

app = modal.App("fairbuy-whisper")
image = (
    modal.Image.debian_slim(python_version="3.11")
    .pip_install("fastapi[standard]", "python-multipart", "faster-whisper")
)
cache = modal.Volume.from_name("fairbuy-whisper-models", create_if_missing=True)

@app.function(
    image=image,
    cpu=2,
    memory=4096,
    timeout=180,
    max_containers=1,
    volumes={"/models": cache},
)
@modal.asgi_app(requires_proxy_auth=True)
def api():
    import os
    import tempfile
    from typing import Annotated
    from fastapi import FastAPI, File, HTTPException, UploadFile
    from faster_whisper import WhisperModel

    model = WhisperModel(
        "base", device="cpu", compute_type="int8",
        download_root="/models",
    )
    cache.commit()  # Persist downloaded weights for later containers.
    web = FastAPI()
    max_bytes = 10 * 1024 * 1024

    @web.post("/transcribe")
    def transcribe(file: Annotated[UploadFile, File()]):
        payload = file.file.read(max_bytes + 1)
        if not payload:
            raise HTTPException(400, "Empty recording")
        if len(payload) > max_bytes:
            raise HTTPException(413, "Recording too large")

        path = None
        try:
            with tempfile.NamedTemporaryFile(delete=False) as tmp:
                path = tmp.name
                tmp.write(payload)
            try:
                from faster_whisper.audio import decode_audio
                audio = decode_audio(path, sampling_rate=16000)
            except Exception:
                raise HTTPException(400, "Unsupported or invalid audio")
            if len(audio) / 16000 > 60:
                raise HTTPException(413, "Recording exceeds 60 seconds")
            segments, info = model.transcribe(audio, vad_filter=True)
            text = " ".join(segment.text.strip() for segment in segments)
            return {"text": text, "language": info.language}
        finally:
            file.file.close()
            if path is not None:
                os.unlink(path)

    return web
```

### Important limits of this example

- The 10 MiB/60-second limits are initial application choices, not Modal defaults. Enforce upload limits on Render before forwarding as well.
- Audio is decoded before duration is known. Production hardening must bound decoding resources and handle malformed/expansion-heavy media; a compressed-file size limit alone is insufficient.
- `max_containers=1` limits initial scaling, not total spend. Avoid increasing concurrency until memory use and model thread safety are measured. Add a concurrency limit/queue if requests could overlap in a container.
- The model cache stores weights, not recordings. Avoid simultaneous first-time downloads; initialize the first container before load testing. A warm-up request can incur charges.
- Model download and initialization can exceed a normal request deadline. Consider downloading a pinned model during image build or a controlled preparation step before deployment if cold starts are too slow.
- The CPU settings and model size are starting estimates. Benchmark Italian/English requests and product names; they are not a latency or accuracy guarantee.
- No request-body, transcript, credential or audio logging should be added by default. Review temporary storage and provider retention settings.

## 5. Deploy and record the URL

Once usage is authorized:

```bash
modal deploy modal_whisper.py
```

Copy the HTTPS URL printed by Modal. With the ASGI app above, append `/transcribe` to the app's base URL. Do not assume an example hostname is your real deployment URL. `modal serve modal_whisper.py` creates an ephemeral development deployment; do not configure Render permanently against its temporary URL.

The API should not allow clients to choose arbitrary model names, GPU types or remote file URLs. Accept uploaded recordings only for the first version.

## 6. Create the service credential

1. Open [Modal Settings: Proxy Tokens](https://modal.com/settings/proxy-auth-tokens).
2. Create a dedicated token for the FairBuy Render integration and select the appropriate environment if supported.
3. Copy the Token ID and Token Secret directly into Render's secret environment configuration. Do not paste them into GitHub, the Wiki, screenshots, chat, or frontend build variables.
4. Keep deployment/CLI credentials separate. Render only needs the Proxy Token to invoke this HTTP service; it does not need permission to deploy or manage Modal apps.

## 7. Configure Render

Set these environment variables on the NestJS backend service:

| Variable | Value |
|---|---|
| `MODAL_WHISPER_URL` | Actual HTTPS app URL ending in `/transcribe` |
| `MODAL_PROXY_TOKEN_ID` | Proxy Token ID from Modal |
| `MODAL_PROXY_TOKEN_SECRET` | Matching secret |

Apply the environment changes using Render's supported save/deploy workflow. Ensure logs do not print environment values, request headers or upstream response bodies containing sensitive data. Keep the URL server-controlled rather than accepting it from the browser.

A Node.js fetch helper inside the backend could use:

```typescript
// Example helper, not a complete NestJS controller.
// Assumes a Node runtime with fetch, FormData and Blob support.
async function transcribeOnModal(audio: Uint8Array, mimeType: string) {
  const url = process.env.MODAL_WHISPER_URL;
  const key = process.env.MODAL_PROXY_TOKEN_ID;
  const secret = process.env.MODAL_PROXY_TOKEN_SECRET;
  if (!url || !key || !secret) {
    throw new Error('Speech service is not configured');
  }

  const body = new FormData();
  body.append('file', new Blob([new Uint8Array(audio)], { type: mimeType }), 'recording');

  const response = await fetch(url, {
    method: 'POST',
    redirect: 'error',
    headers: { 'Modal-Key': key, 'Modal-Secret': secret },
    body,
    signal: AbortSignal.timeout(120_000),
  });
  if (!response.ok) {
    // Map status to a safe application error; do not expose credentials or raw bodies.
    throw new Error(`Speech service failed (${response.status})`);
  }
  // Validate the JSON schema and bound transcript size before using the result.
  return await response.json();
}
```

Do not set multipart `Content-Type` manually; fetch supplies its boundary. The 120-second caller timeout and 180-second function timeout are starting choices to align with actual Render/Modal request limits. Cancellation at Render does not guarantee Modal inference has stopped or ceased billing. Do not automatically retry a timed-out transcription: the previous invocation may still be running.

The NestJS controller must verify the user's Supabase token, enforce duration/size policy and per-user quotas, and map upstream failures to appropriate application responses. CORS protects the browser-to-Render interface only; it does not authenticate Render-to-Modal calls.

## 8. Verification checklist

Use a short non-sensitive test recording. Do not place live credential values in shell history; the following references environment variables already populated through secure configuration.

```bash
# Expected rejection: no proxy credential.
curl --fail-with-body -F 'file=@sample.wav' "$MODAL_WHISPER_URL"

# Expected JSON transcript with the correct service credential.
curl --fail-with-body \
  -H "Modal-Key: $MODAL_PROXY_TOKEN_ID" \
  -H "Modal-Secret: $MODAL_PROXY_TOKEN_SECRET" \
  -F 'file=@sample.wav' \
  "$MODAL_WHISPER_URL"
```

- Missing credentials must be rejected by the Modal proxy (documented as HTTP 401); invalid credentials must also be rejected.
- Confirm an authenticated Italian and English sample returns plausible text; manually check product names, prices and quantities.
- Empty, oversized and invalid recordings must fail cleanly. Test excessive decoded duration too.
- Verify cold-start and warm latency separately, then test simultaneous requests and quota behavior.
- Test via the Render backend, not just a developer laptop. Confirm the PWA never receives the Proxy Token.
- Inspect billing, logs and temporary-file cleanup. An HTTP 200 alone does not prove transcript quality or privacy behavior.

## 9. Optional GPU upgrade

If CPU performance is insufficient, build and test a separate GPU-compatible image. faster-whisper/CTranslate2 requires matching CUDA/cuDNN libraries; adding `gpu=` to the CPU example alone is not a validated GPU deployment. Start from the current faster-whisper requirements or Modal's official GPU Whisper example and benchmark one suitable GPU with a strict container limit. That example uses Transformers, not faster-whisper: do not mix their initialization APIs.

Keep the same authenticated HTTP contract so Render does not need to change. GPU cold starts and idle/warm costs can outweigh savings for infrequent short requests.

## 10. Rotation and troubleshooting

- **Credential rejected:** check the Proxy Token ID/Secret pair, whitespace, environment scope and `requires_proxy_auth=True`. Do not substitute a Modal deployment token.
- **404:** verify the deployed app URL and `/transcribe` path.
- **Slow first request:** inspect model download/load and cold-start timings; choose controlled caching or a measured warm-container policy.
- **Out of memory:** reduce concurrency/model size or increase memory after measuring.
- **429/queue/timeout:** surface temporary unavailability, preserve text input, and avoid unbounded retries.
- **Token rotation:** create a replacement, update both Render variables, apply the change and verify a successful call; then revoke the old token and verify it no longer works.
- **Unexpected costs:** stop the deployment through Modal's supported controls, inspect usage, and do not assume closing the browser cancels server work.

## References

- [Modal Proxy Tokens and official bearer format](https://modal.com/docs/guide/webhook-proxy-auth)
- [Modal Web Functions and ASGI deployment](https://modal.com/docs/guide/webhooks)
- [Modal Whisper GPU example](https://modal.com/docs/examples/batched_whisper)
- [faster-whisper requirements](https://github.com/SYSTRAN/faster-whisper)
- [Render environment variables](https://render.com/docs/configure-environment-variables)

Back to [[Audio: STT and TTS|Audio]] and [[Architecture]].
