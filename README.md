# KangKlip

**Turn long-form videos into short-form clips with on-demand GPU compute on Nosana.**

KangKlip is an AI-assisted video repurposing prototype. Submit a video URL, choose the number and duration of clips, and the backend orchestrates a container job on Nosana. The worker transcribes the source, identifies candidate highlights, renders vertical clips, and stores the resulting files and processing artifacts in Cloudflare R2.

[Watch the demo](https://youtube.com/shorts/FciZfCPEmoA?si=Nmxq1pxfwOv9nnmB)

![Backend](https://img.shields.io/badge/Backend-Express%20%2B%20TypeScript-2f74c0)
![Frontend](https://img.shields.io/badge/Frontend-Next.js-000000)
![Worker](https://img.shields.io/badge/Worker-Python-3776ab)
![Compute](https://img.shields.io/badge/Compute-Nosana-3a72ff)
![Storage](https://img.shields.io/badge/Storage-Cloudflare%20R2-f38020)
![Queue](https://img.shields.io/badge/State-Redis-dc382d)
![Credits](https://img.shields.io/badge/Credits-Solana-9945ff)

## Why KangKlip

Creators often have hours of source footage but need multiple short, vertical edits for platforms such as YouTube Shorts, TikTok, and Instagram Reels. Manually finding moments, reframing footage, and exporting each clip takes time.

KangKlip explores a GPU-backed workflow that automates the first pass:

- **Transcript-driven highlights:** use speech transcription and LLM-assisted selection instead of simply cutting the beginning of a video.
- **Vertical output:** render clips in a 9:16 format, with face-aware framing and a center-crop fallback.
- **On-demand compute:** submit isolated container workloads through the Nosana SDK rather than requiring a dedicated GPU server.
- **Auditable outputs:** save the transcript, chunk data, edit decision list, metadata, and rendered clips under a per-job R2 prefix.
- **Wallet-based credits:** prototype USDC top-ups and on-chain credit accounting on Solana.

## Demo flow

1. Paste a supported video URL.
2. Choose clip count, clip duration, and output language.
3. The backend creates a job and submits a container deployment to Nosana.
4. The worker downloads the source and runs the processing pipeline.
5. The worker uploads clips and supporting artifacts to R2, then calls the backend callback.
6. The frontend displays job status and clip previews. A clip can be unlocked for download with a credit.

## Architecture

```text
                         ┌──────────────────────┐
                         │     Next.js UI       │
                         └──────────┬───────────┘
                                    │ HTTP API
                         ┌──────────▼───────────┐
                         │ Express / TypeScript │
                         │ job + wallet APIs    │
                         └──────┬─────────┬─────┘
                                │         │
                       job state│         │create/start deployment
                                ▼         ▼
                           ┌────────┐  ┌──────────────────┐
                           │ Redis  │  │ Nosana GPU node  │
                           └────────┘  │ Python container │
                                       └────────┬─────────┘
                                                │
                            download → ASR → highlight selection
                                      → vertical rendering
                                                │
                                       ┌────────▼────────┐
                                       │ Cloudflare R2   │
                                       │ clips + artifacts│
                                       └────────┬────────┘
                                                │ callback
                                       ┌────────▼────────┐
                                       │ Express backend │
                                       └─────────────────┘

        Solana program: USDC top-up and on-chain user credit balances
```

### Processing pipeline

- **Download and audio extraction** — retrieve the source video and prepare audio for transcription.
- **Speech recognition** — Faster-Whisper generates the transcript.
- **Chunking** — split transcript material into manageable windows.
- **Highlight selection** — send transcript context to an LLM endpoint; use a heuristic fallback if selection fails.
- **Vertical rendering** — FFmpeg produces 9:16 clips, with OpenCV DNN face detection used for framing when available and center crop as fallback.
- **Artifact storage** — upload clips and intermediate JSON artifacts to Cloudflare R2.
- **Completion callback** — report success or failure to the backend.

The worker checks whether NVIDIA NVENC is available and uses it when supported; otherwise it falls back to software encoding with libx264. Actual acceleration depends on the GPU node, driver, and container runtime capabilities.

## Nosana integration

The backend uses `@nosana/sdk` to:

1. Create a deployment for a job.
2. Select the configured Nosana market.
3. Define a container workload using the configured worker image and GPU requirement.
4. Pass job-specific environment variables to the container.
5. Start the deployment and track its identifier in Redis.
6. Receive the worker's completion callback.

The current implementation creates one replica per job, uses the `SIMPLE` deployment strategy, and configures a 60-minute timeout. The backend also checks the market's required-image list and records whether the configured worker image appears in that list.

This documents the integration implemented in the repository. It should not be read as a claim that every deployment has been independently load-tested or that every GPU market has identical runtime capabilities.

## Solana credit prototype

KangKlip includes an Anchor program at `programs/kangklip_credits`.

- Users connect a wallet and sign a short-lived authentication challenge.
- The client requests a USDC payment instruction and submits the signed transaction.
- The program transfers USDC to its vault and increments the user's `UserCredit` PDA.
- The backend can submit a `consume_credit` instruction using its configured spender key.
- Credit balances are stored on-chain and do not expire.

The current product flow charges **one credit when unlocking a clip for download**. The pricing page also describes a proposed two-credit generation fee, but **job creation currently does not enforce or deduct that generation fee**. Treat that fee as planned product pricing, not an implemented charge.

Required backend variables for the Solana flow:

- `SOLANA_RPC_URL`
- `USDC_MINT`
- `TREASURY_ADDRESS`
- `CREDITS_PROGRAM_ID`
- `SPENDER_KEYPAIR`

## Current implementation status

| Area | Implemented in repository | Validation caveat |
|---|---|---|
| Web application | Next.js routes for landing, generation, job status, top-up, and pricing | Requires configured backend and services |
| API and job orchestration | Express API, Redis job state, Nosana SDK deployment creation/start | Successful live execution depends on valid Nosana credentials, market, and image |
| Video worker | Python pipeline for download, transcription, selection, rendering, R2 upload, and callback | End-to-end reliability and performance need testing on target GPU markets |
| Video framing | OpenCV DNN face detection with fallback crop | Detection quality depends on source footage and model availability |
| Artifact storage | Cloudflare R2 object upload and signed access | Requires working R2 credentials and bucket |
| Wallet and credits | Wallet challenge/verification, Anchor program, USDC top-up and credit debit paths | Mainnet deployment/configuration and payment flow must be verified independently |
| Generation fee | Described in pricing copy | Not currently enforced by `POST /api/jobs` |

**Not included in the current scope:** text-to-video and image-to-video generation. Those are future product directions, not capabilities of the current clip-generation pipeline.

## Repository layout

```text
backend/                  Express + TypeScript API and Nosana orchestration
frontend/                 Next.js application
worker/                   Python video-processing container
programs/kangklip_credits/ Anchor program for USDC-backed credits
.github/workflows/        Container image build workflows
```

## Local development

### Prerequisites

- Node.js and npm
- Python/container tooling for the worker
- Redis
- Cloudflare R2 bucket and credentials
- LLM API endpoint and model configuration
- Nosana API credentials and a market with the required worker image
- Solana RPC and program configuration if testing wallet/credit features

### Start the application

```bash
cp .env.example .env
# Fill in the required values in .env

# Start Redis (if it is not already running)
redis-server --daemonize yes

# Backend
cd backend
npm install
npm run dev
```

In another terminal:

```bash
cd frontend
npm install
NEXT_PUBLIC_API_BASE=http://localhost:8000 npm run dev
```

The local worker image can be built with:

```bash
cd worker
docker build -t kangklip-worker:latest .
```

The repository's `run_local.sh` is also available for the local application workflow. Redis must be available separately.

## API overview

| Endpoint | Purpose |
|---|---|
| `POST /api/jobs` | Create a video-processing job |
| `GET /api/jobs/{job_id}` | Read job status and progress |
| `GET /api/jobs/{job_id}/results` | List generated clips and lock state |
| `POST /api/callback/nosana` | Receive worker completion/failure callback |
| `POST /api/auth/challenge` | Create wallet-signing challenge |
| `POST /api/auth/verify` | Verify wallet signature |
| `GET /api/credits/balance` | Read on-chain credit balance |
| `POST /api/credits/topup/usdc/intent` | Build a USDC top-up instruction |
| `POST /api/credits/topup/usdc/confirm` | Confirm a submitted top-up transaction |
| `POST /api/jobs/{job_id}/clips/{clip_file}/unlock` | Spend one credit to unlock a clip |
| `GET /api/jobs/{job_id}/clips/{clip_file}/preview` | Get a short-lived preview |
| `GET /api/jobs/{job_id}/clips/{clip_file}/download` | Get an unlocked clip download |

Job-specific result and clip routes require the `x-job-token` returned at job creation. Credit routes require the `x-auth-token` returned after wallet verification.

## Configuration

### Backend

The backend reads configuration from environment variables. Core variables include:

- Nosana: `NOSANA_API_BASE`, `NOSANA_API_KEY`, `NOSANA_WORKER_IMAGE`, `NOSANA_MARKET`
- Redis: `REDIS_URL`
- R2: `R2_ENDPOINT`, `R2_BUCKET`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`
- Callback: `CALLBACK_BASE_URL`, `CALLBACK_TOKEN`
- LLM: `LLM_API_BASE`, `LLM_MODEL_NAME`, optional `LLM_API_KEY`
- Solana: `SOLANA_RPC_URL`, `USDC_MINT`, `TREASURY_ADDRESS`, `CREDITS_PROGRAM_ID`, `SPENDER_KEYPAIR`

Optional frontend CORS configuration: `CORS_ORIGINS` (comma-separated origins).

### Worker

The worker receives job, storage, LLM, and callback configuration through container environment variables. Core values include:

- Job: `JOB_ID`, `VIDEO_URL`, `CLIP_COUNT`, `MIN_CLIP_SECONDS`, `MAX_CLIP_SECONDS`, `OUTPUT_LANGUAGE`
- R2: `R2_ENDPOINT`, `R2_BUCKET`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_PREFIX`
- Callback: `CALLBACK_URL`, `CALLBACK_TOKEN`
- LLM: `LLM_API_BASE`, `LLM_MODEL_NAME`, optional `LLM_API_KEY`

Rendering can be tuned with optional variables such as `RENDER_RESOLUTION`, `RENDER_MAX_FPS`, `RENDER_CRF`, `RENDER_PRESET`, `CAPTION_FONT`, and caption layout settings.

## Artifacts

Each job writes to a predictable R2 prefix:

```text
jobs/{job_id}/
  manifest.json
  transcript.json
  chunks.json
  edl.json
  meta.json
  video_stats.json
  face_log.json
  clip_01.mp4
  clip_02.mp4
```

The manifest records generated clip metadata. Intermediate artifacts make it easier to inspect what the pipeline produced and diagnose failures.

## Engineering challenges and next steps

Current engineering focus:

- Making GPU workloads reproducible across Nosana nodes and container environments.
- Handling video download, ASR, and rendering failures without losing job state.
- Keeping output artifacts deterministic and traceable per job.
- Coordinating off-chain job access with on-chain credit accounting.

Next steps:

- Run and document repeatable end-to-end jobs on selected Nosana GPU markets.
- Add stronger automated tests for deployment lifecycle, worker callbacks, and failure recovery.
- Decide and implement the generation-credit policy before presenting it as an enforced charge.
- Measure processing time, GPU utilization, and cost per source-video duration.
- Evaluate text-to-video and image-to-video as a separate future workload.

## Security and operational notes

- Keep Nosana, R2, callback, LLM, and Solana secrets out of source control.
- Use a strong callback token and rotate it if exposed.
- The worker image should contain its runtime dependencies and required model assets; avoid relying on ad-hoc runtime installs.
- GPU encoding and inference behavior depends on the node's driver/runtime support.
- Signed preview/download URLs should be treated as temporary access credentials.

## License

See the repository's license file.
