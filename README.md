# dsnn AI1 Model Grabber

## MAGI-2 Studio — Testing

Use **MAGI-2 Studio → Install selected** on a grabber image with the isolated runtime bridge. The launcher can fetch this tile from `main` when `LAUNCHER_AUTO_UPDATE=1`. Finish any queued jobs first. MAGI-2 runs its own ComfyUI, Python 3.12 and PyTorch 2.11 CUDA 13 environment. It shares the model, input and output folders with the native installation. MiniMax keeps its own environment. Only one isolated worker can be active at a time.

- Target an RTX 5090 with driver 580 or newer, at least 64 GB system RAM and 380 GB of fast local NVMe space. The models total 304.3 GB (283.4 GiB). The launcher checks free space, dependencies and GPU support before the large downloads. A slow disk can make each sampling step take longer.
- Keep all five bundles selected for the nine original workflows and three RefMods workflows. The launcher uses the Hugging Face CLI and checks all 68 files against their SHA-256 values. Leaving out the Wan VAE installs only the text workflow. Uncheck other bundles only if their files are already installed. An install preserves edited workflows.
- Open **ComfyUI → Workflows → MAGI-2 Studio**. Start with **02 Draft · 480p** to check your photo and prompt. Use **01 Reference photo · 5090 720p** for a five-second 1280 × 720 clip at 25 fps. Select your photo in the upload node before queuing. Use **06 First frame to video** when the photo must be the opening frame. Other presets cover 512p, portrait, text, multiple photos, video and audio references.
- The installer tests SageAttention on the GPU. If that check fails it sets the generated workflows to PyTorch attention. The [node author](https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI/tree/09e91e2ac0f0a3610e6f09506319aebef03f9363) reports that the 720p preset needs about 28 GB of free VRAM. Release other models before queuing.

MAGI-2 is for **non-commercial use only** under the [MAGI Model Community License](https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI/blob/09e91e2ac0f0a3610e6f09506319aebef03f9363/LICENSE).

### Using RefMods

Keep the **Wan 2.2 VAE** bundle checked. Running **Install selected** again verifies existing models and adds [Hearmeman’s RefMods](https://github.com/Hearmeman24/MAGI-2-RefMods/tree/fbebb5ff53c5da42aa6c9e6f0564be870ae42b86) to MAGI-2 Studio. No extra model weights or LoRA training are needed.

1. Open **ComfyUI → Workflows → MAGI-2 Studio → RefMods**. Choose **Create from photo upload** for one image. For several photos of the same person, put them in `ComfyUI/input/refmod_images/` and open **MAGI-2 RefMod - Create**. Use a separate input folder for each person.
2. Enter a unique name such as `alex`, leave **Save** enabled and run once. Reusing the same name and subfolder replaces the previous file. Full Reference keeps more detail. Compressed Reference uses fewer tokens.
3. Open **MAGI-2 - RefMods - Custom Prompt**, press **R** to refresh and select `people/alex`. Replace `<zara>` in the example prompt with `<alex>`. The loader accepts up to eight characters with separate strengths. Begin with one at 1.0.
4. Choose the resolution, aspect ratio and duration. For the 5090 preset settings, choose 720p and 16:9, then set the sampler to 25 fps, 5 seconds and 16 steps. Start at 480p if memory is tight.

RefMods are experimental. Files in `ComfyUI/models/magi2_refmods/people/` **contain the photos**. Keep them private and back them up before deleting your instance. To reuse one on a new instance, copy the file to the same folder and refresh the list. MiniMax H3 RefMods use a different file format.

### Guide MAGI-2 with a source video

Leave **Wan 2.2 VAE** selected and run **Install selected**. Open **ComfyUI → Workflows → MAGI-2 Studio**. Both motion workflows use the existing MAGI-2 models.

- **10 Motion · photo + video** takes an appearance photo (`figure_1`) and a driving clip (`video_1`). The photo can have a different pose from the first frame.
- **11 Motion · RefMod + video** takes the clip and a saved MAGI-2 character. Pick the entry in the loader, then change `<alex>` in the prompt to the character's saved name. Keep the angle brackets. The workflow expands it to the character's reference photos.

Choose a continuous shot. Set **start_time** in **Video Slice** and set **Seconds** to a duration available in the clip, from 2 to 30 seconds. This single value sets both the reference window and the requested output duration. The model rounds to a supported frame count. Try 5 seconds at 896 × 512 and 25 fps first. For portrait, swap width and height in the sampler. Describe the key actions in order. A reference can also influence the scenery, camera and sound. Silent video is supported. The output audio is generated.

[HmAI preprocesses reference video at 12.5 fps](https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI/blob/09e91e2ac0f0a3610e6f09506319aebef03f9363/backend/references.py#L562-L572). The clip guides action and timing. Exact poses, identity and frame alignment can drift. Shorten complex shots and lower the resolution if memory is tight.

## MiniMax H3 RefMod Studio

Run **Install selected** on **MiniMax H3** or **MiniMax H3 V2**. Keep the tile's Ref2VA model, Qwen encoder and both H3 VAEs selected for all five workflows. The launcher checks [the pinned H3 pack](https://github.com/Luisacaotica/ComfyUI-MiniMaxH3Mod/tree/22ca77e247375dd47fc7340286b5f391887d3410) in the running worker and installs workflows for the models it sees. The original tile and V2 use different model filenames.

1. Open **ComfyUI → Workflows → MiniMax H3 → RefMod Studio**. Choose **01** for one photo, **02** for up to eight images in `ComfyUI/input/h3_refmod_images/`, **03** for one video in `ComfyUI/input/h3_refmod_video/` or **04** to upload audio. The video preset samples up to 49 frames.
2. Enter a unique name in the extraction node before running. Reusing the same name can overwrite your earlier save. Start with **Full Reference** for detail. **Compressed Reference** reduces the reference token count and can change likeness.
3. Refresh the model lists with **R**. Open **05 Generate with RefMods**, select a saved reference in **mod_1**, adjust the prompt and run. The loader accepts up to eight entries. Each strength controls one entry and retention scales the whole bundle. The default uses 20 Euler steps with no turbo LoRA.

Back up `ComfyUI/models/refmods/` before releasing the instance. H3 and MAGI-2 use separate RefMod formats and folders. Keep personal references private.

## SNN Prism Studio

Select **SNN Prism Studio → Install selected**. The default 18 files total about 66.3 GB of models and configuration. Allow additional disk space for the isolated CUDA 13 environment, input clips and outputs. A 32 GB RTX 5090 with driver 580 or newer and at least 64 GB system RAM is the target. Leave model offloading enabled. The installer uses the existing Hugging Face CLI path with pinned revisions and SHA-256 checks. No weights or tokens are embedded in the image.

Review the [MiniMax H3 licence](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) and the terms for each model before installation. Only process footage, voices and photographs you have permission to use.

After verification, open **ComfyUI → Workflows → SNN Prism**. Start with **01 Reference to Video** for photographs or **02 Replace Person** for source footage. Select your own inputs before queuing. Workflows 03–06 handle mask review, small face repair, finishing with RelayVSR and RIFE, and cast repair. Workflow 07 is the [Kandinsky 6 SR](https://github.com/kandinskylab/kandinsky-video-sr/tree/7bbb6024f9a06b34d40103fc11df562a96e2c03f/comfyui) example. The eight Kandinsky files toggle together. Leave them selected for workflow 07 or the Kandinsky background option in 06.

The six Prism API exports live under `user/default/snn-prism-api` in the isolated runtime, next to the editable workflows folder. A rerun preserves edited workflows. If a custom node folder has local changes, move it aside before reinstalling. The installer also checks the 13 Prism node types, Kandinsky SR, Bond, native video nodes and OpenCV face support.

## SNN KRAST pipeline

The **SNN KRAST** tile installs the original image-generation stack plus the
FaceSwap/SeedVR2 workflow resources: **41 default-selected files, about 101 GB**.
39 resources use the existing fast HF CLI path; RedQW and its companion LoRA
use their verified Civitai sources. Set `HF_TOKEN` and `CIVITAI_TOKEN` in your
template. The installer checks all 62 workflow node types, enables the baked
SageAttention 2 backend and runs automatic scratch warmup jobs. Your uploaded
workflow is unchanged. [Setup and workflow instructions](docs/snn-krast.md).

A lightweight, single-page workflow launcher that runs next to stock ComfyUI on
RunPod.

## What is included

- Stock `runpod/comfyui:cuda12.8`, pinned to a known image digest.
- ComfyUI on port `8188`.
- JupyterLab on port `8888`.
- dsnn Model Grabber on port `3000`.
- Hugging Face CLI downloads (with a toggleable Xet engine) plus native `wget` downloads for other sources, with resumable `.part` files and visible progress.
- Expandable workflow tiles with per-resource selection, live selected-size totals,
  and workflow-specific model groups.
- Workflow and custom-node installation from a declarative JSON catalog.
- Bounded, cancellable Git and pip operations so a stalled custom-node install cannot hang indefinitely.
- Docker-warmed custom-node dependencies and prebuilt `dlib` for faster FaceAnalysis setup.
- Redacted timing diagnostics at `/api/diagnostics/report` for support and troubleshooting.
- A Custom Models queue for direct downloads into any ComfyUI model folder.
- Permanent ComfyUI and JupyterLab header links using the matching RunPod proxies.
- Optional launcher updates from GitHub at container startup.

The catalog includes 14 installers. Expand a tile to see the selected files and their total size.

- MiniMax H3 Motion Control, WAN Motion Control and Motion Control GOD Edition
- MiniMax H3, MiniMax H3 V2 and DarkDesire H3
- Krea 2 Extended, Krea2 Pro, Krea 2 Community and Image Edit
- KRQW2.1, KRAST and SNN KRAST
- Openjutsu-Genjutsu Testing

KRQW2.1 installs REDGPT FP8, Krea 2 Turbo FP8, its Civitai LoRA, Qwen3-VL
8B BF16 and 4B FP8 text encoders, Qwen Image 2.1 VAE BF16 and Krea 2 Real VAE.
Expand the tile to change the selection. Files already
installed by another preset are verified and reused. The preset updates ComfyUI
before setup and installs six pinned node packs: rgthree, Custom Scripts,
SeedVR2 Video Upscaler, Easy Use, Regeneration Gate and Bond Node Suite. The gate retains its
upstream repository and node identifiers so existing KRQW2.1 workflows load.
Set `CIVITAI_TOKEN` (or `CIVITAI_API_TOKEN`) on the pod for REDGPT and the Civitai
LoRA; without it those two files are skipped with warnings. Hugging Face files
continue to use the existing `hf download` path. This preset installs dependencies;
it does not include the product workflow JSON. SeedVR2 can download its own
upscaler weights when its node first runs; they are not among these seven files.

The catalog installs only models, supporting files and custom nodes. Product
workflow JSON files are deliberately not included.

Model download failures are reported as warnings while remaining files continue.
Custom-node or system-tool failures prevent a workflow from being marked ready.

Every pipeline includes Bond Node Suite, pinned to a reviewed Git commit.
ExifTool is installed as the Debian package `libimage-exiftool-perl`, together
with FFmpeg. Both are baked into new images using `apt-get`; older images install
missing tools automatically during workflow setup. The launcher checks that
`exiftool -ver` and `ffmpeg -version` work before proceeding.

Custom nodes are cloned into a temporary folder and exposed to ComfyUI only
after their pinned checkout and package initializer are present. Python
requirements use ComfyUI's configured environment and constrain its existing
Torch, TorchVision, TorchAudio, TorchCodec and NumPy versions. Retrying a manual
node install repairs requirements even when the repository is already there.

After setup, the launcher restarts ComfyUI and checks its live `/object_info`
registry for every selected node pack. SeedVR2 requires all four of its node
types; Bond requires all 26. The setup panel lists each package's verification
result. Failed installs, missing registrations and failed restarts produce an
error instead of a ready message. Transient network failures receive one retry.
The existing HF CLI transfer path is unchanged.

Krea 2 Extended uses the original CRT-Nodes 2.2.0 pin
(`7e277170b525a07fc4a9b6fd1e87ee00ec9628e4`), also used by Motion Control
GOD Edition. CRT 2.18.0 imports MiniMax H3 core modules during package startup
and cannot load on the older stock RunPod ComfyUI. This rollback does not
upgrade ComfyUI or change model downloads; rerunning setup selects the older
CRT checkout and restarts ComfyUI for registration verification.

The initial setup waits for ComfyUI and its configured Python environment.
`COMFYUI_READY_TIMEOUT` defaults to 600 seconds; `COMFYUI_RESTART_TIMEOUT`
defaults to 300 seconds to allow custom-node imports on the first restart.

The bundled Windows installers also include Bond Node Suite. On Windows,
install ExifTool separately and add `exiftool.exe` to PATH; the `apt-get`
installation applies to the Linux RunPod and Vast templates.

Some custom nodes expect a model inside their own directory. Catalog
`model_links` place the already-downloaded model at that private path with a
hard link when possible, falling back to a copy, so the model is not downloaded
again.

## Custom models

The **Custom models** section accepts a direct HTTP(S) model link and a target
folder inside `ComfyUI/models`. It includes ComfyUI's standard model locations,
discovers existing folders on the pod and can create a new custom subfolder.

Every click adds one download to a single serial queue. Custom downloads always
start from scratch: an existing `.part` file is removed before the request. A
complete model with the same filename and recognized size/checksum is skipped
and shown under **Downloaded models** instead of being overwritten.

## Custom nodes

The **Custom nodes** section accepts GitHub repository links and processes every
click through one serial install queue. Repositories are cloned into a temporary
folder, their `requirements.txt` is installed with ComfyUI's Python environment,
and the completed folder is then moved into `ComfyUI/custom_nodes`.

Git and pip work has bounded timeouts. Workflow installs can be cancelled during
those phases, and pip first avoids build isolation so it reuses the image's CUDA
packages; it retries normally only when a missing build backend requires it.

An existing checkout with the same Git origin is shown as already found. Failed
clones or dependency installs remove their temporary folder instead of leaving
an incomplete custom node behind. Newly installed nodes require a ComfyUI
restart before they become available; the **Restart ComfyUI** button performs
that restart without restarting the pod.

## Diagnostics

`/api/diagnostics` returns recent workflow download and command timings as JSON.
`/api/diagnostics/report` is a plain-text version suitable for support requests.
Neither endpoint includes download URLs, filesystem paths or credentials.

## RunPod template

Use:

```text
Container image: sdcioba/comfyui-workflow-launcher:2.4-test
HTTP ports:      3000, 8188, 8888
Container disk:  at least 150 GB for the full SNN KRAST selection and working space
```

No persistent volume is required. The public service URLs follow RunPod's normal
format:

```text
https://POD_ID-3000.proxy.runpod.net
https://POD_ID-8188.proxy.runpod.net
https://POD_ID-8888.proxy.runpod.net
```

Set `JUPYTER_PASSWORD` in the RunPod template before exposing JupyterLab.
The header links use the pod's `8188` and `8888` HTTPS proxy addresses; override
them with `COMFYUI_PUBLIC_URL` and `JUPYTER_PUBLIC_URL` for custom domains.

### RunPod/Vast parity (2.3)

The RunPod catalog, pinned node setup, SeedVR2 compatibility checks and Impact
Pack frontend repair match the Vast grabber. RunPod retains its stock base image,
ComfyUI directory and proxy URL conventions; Vast's portal and supervisor are
not copied over.

HF downloads still run through the existing `hf download` CLI command. As on
Vast, its child process now enables `HF_XET_HIGH_PERFORMANCE=1`, removes
`HF_HUB_DISABLE_XET`, and defaults `HF_XET_NUM_CONCURRENT_RANGE_GETS` to `32`.
An explicit `HF_XET_NUM_CONCURRENT_RANGE_GETS` in the template is preserved.
`LAUNCHER_HF_XET_RANGE_GETS` supplies an alternative default. These settings do
not guarantee a specific network speed or change model versions/quantizations.
Published images carry the source Git commit in their OCI revision label.

Set `HF_TOKEN` when using Image Edit, and make sure the
token's account has accepted the applicable Hugging Face model licenses.
Version 2.3 and later never embed a Hugging Face token in the image. Supply
`HF_TOKEN` in the RunPod template's environment variables. An optional read-only
token file mounted at `HF_TOKEN_FILE` is also supported; the environment takes
precedence. GitHub Actions needs only `DOCKERHUB_TOKEN` to publish the image.

## Remote UI updates

At startup, the baked bootstrapper checks:

```text
LAUNCHER_GITHUB_REPO=simbo1005/AI1-Model-Grabber-DC
LAUNCHER_GITHUB_REF=main
LAUNCHER_AUTO_UPDATE=1
```

If the repository is public, no GitHub credential is required. If it is private,
the pod needs `GITHUB_TOKEN`. When GitHub is unavailable or the downloaded source
is invalid, the launcher safely falls back to the version baked into the image.

Changes to HTML, CSS, JavaScript, the Python launcher or `catalog/workflows.json`
therefore appear on newly started pods without rebuilding the image, provided
they do not introduce new Python packages.

## Workflow catalog

Workflow tiles live in `catalog/workflows.json`. A real workflow can define files
and custom nodes:

```json
{
  "id": "example-workflow",
  "title": "Example Workflow",
  "description": "Installs everything needed for the example.",
  "badge": "IMAGE",
  "accent": "#b8ff5a",
  "estimated_size": "18.4 GB",
  "update_comfyui": true,
  "files": [
    {
      "name": "example-model.safetensors",
      "url": "https://huggingface.co/owner/repo/resolve/main/model.safetensors",
      "destination": "models/diffusion_models/example-model.safetensors",
      "size_bytes": 123456789,
      "sha256": "optional-sha256",
      "auth": "huggingface"
    },
    {
      "name": "Example workflow",
      "url": "https://example.com/workflow.json",
      "destination": "user/default/workflows/example.json",
      "auth": "none"
    }
  ],
  "custom_nodes": [
    {
      "name": "Example-ComfyUI-Node",
      "repo": "https://github.com/example/Example-ComfyUI-Node.git",
      "ref": "pin-a-tag-or-commit-here",
      "install_requirements": true
    }
  ]
}
```

Every file in a workflow is shown as a checkbox, grouped from its destination
folder (diffusion models, LoRAs, VAEs, text encoders, upscale models and support
resources). Existing entries are selected by default. Set
`"default_selected": false` on a file only when it should be offered but not
preselected. A resource belongs only to the workflow entries that contain it,
so architecture-specific additions must be placed only in their compatible
pipeline. Download URLs and authentication data remain server-side.

Krea 2 Raw is available in the Krea tile but is intentionally not preselected.
The four `simbo926/rmdl` LoRAs are hosted in a gated repository and therefore
require `HF_TOKEN`. The Apache-2.0 NiceGirls and KNP resources are mirrored with
upstream attribution at `simbo926/dsnn-krea2-resources`; other public additions
continue to use their revision-pinned original sources.

Set `update_comfyui` to `true` when a preset requires the newest ComfyUI code.
Before downloading that preset, the launcher updates from
`Comfy-Org/ComfyUI:master` and installs its requirements into the ComfyUI Python
environment. The standard end-of-preset restart then loads the new version.

Supported file authentication values are `none`, `huggingface`, `civitai` and
`github`. Corresponding environment names are documented in `.env.example`.
Download URLs and authentication details are not returned by the public catalog
API.

## Local Windows installers

Standalone Windows installers for Dataset Generator, Krea 2 and MiniMax H3 live
in `local-installers/`. Copy the required `.bat` file directly into the main
ComfyUI directory—the folder containing `models` and `custom_nodes`—and run it
while ComfyUI is stopped. The scripts verify SHA-256 checksums, install pinned
custom-node versions and their requirements, and retain successful items if a
later item fails. Dataset Generator reads a gated-model token from `HF_TOKEN` or
prompts for one. MiniMax H3 also updates ComfyUI before installing its files.

## Security note

Do not treat a token supplied to a user-controlled pod as secret. A person with
Jupyter, SSH or container access can inspect the environment, filesystem and
running processes. Never commit tokens to GitHub.

The 2.3 publishing workflow does not read the GitHub `HF_TOKEN` secret and never
places provider credentials in the final image. Older published images may
contain the previously embedded download credential. Revoke/rotate that token:
publishing a clean image cannot remove credentials from old downloadable layers.
Use a new, fine-grained read token in your own RunPod template.

For production gated models, prefer one of:

1. Bake distributable model files into independent Docker layers.
2. Require each pod owner to provide a fine-grained read-only token.
3. Issue short-lived download URLs from a separate trusted service.

The launcher supports `HF_TOKEN` and `CIVITAI_TOKEN` for controlled/private use,
but it cannot hide those values from the owner of the pod.

## Local launcher development

Create a Python environment and install:

```text
pip install -r requirements-launcher.txt pytest
```

Then run:

```text
DEMO_DURATION_OVERRIDE=1 python -m uvicorn launcher.app:app --port 3000
```

On Windows PowerShell, set environment variables with `$env:NAME="value"` first.

## Impact Pack frontend compatibility

Workflow setup and manual node repair apply a targeted compatibility fix to
the pinned Impact Pack script (upstream issue #1244). It preserves restored
switch inputs, captures the full stack for older frontend load paths, and uses
the node-object connection API. It does not change model downloads or Python
dependencies. Original JavaScript is retained as `impact-pack.js.dsnn-backup`,
which ComfyUI does not load as an extension.

To repair an already installed pack without reinstalling models, run the
standard-library-only `launcher/impact_compat.py` with the ComfyUI directory or
the Impact Pack repository directory as its argument. Then hard-refresh the
browser and reopen the original workflow JSON; a backend restart is not required.
Do not overwrite the original workflow with a partially loaded graph.

The isolated JavaScript regression harness accepts the repaired upstream script:
`node tests/impact_frontend_regression.cjs /path/to/impact-pack.js`. It exercises
repeated workflow restores, deep stacks, dynamic inputs, manual connections and
inverse-switch output preservation without a GPU.

## Build manually

```text
docker build --platform linux/amd64 -t sdcioba/comfyui-workflow-launcher:2.4-test .
docker push sdcioba/comfyui-workflow-launcher:2.4-test
```

Alternatively, run the included GitHub Actions workflow after adding repository
secret named `DOCKERHUB_TOKEN`. Test builds publish only the requested tag;
select `publish_latest` only when promoting a tested release.

## November upstream preview

See [the integration notes](docs/upstream-2026-11-16.md) for the new tiles, isolated CUDA 13 runtime, preserved DSNN features and preview image tags.

## SNN KRAST resource refresh (17 November 2026)

SNN KRAST downloads REDQW21 Unlocked v2/v3, Vérité Realism, the Krea 2 LoRA with `sshs_legacy_hash=2534bbff`, and the Qwen Image 2.1 texture-fix VAE from `simbo926/dsnn-krea2-resources`, using the existing HF CLI transfer path. The Engineer BF16 text encoder also uses that HF mirror in both SNN KRAST and Krea 2 Extended. All additions are selected by default. REDQW v2 keeps its previous installed filename so existing workflows resolve it; v3 has its own filename. The separate companion KRQW2.1 LoRA still uses its existing Civitai source.

The pipeline includes `krea2RealVae_v10.safetensors` from its verified HF mirror, selected by default. It also installs `4xNomosWebPhoto_RealPLKSR.pth` from the [verified HF mirror](https://huggingface.co/panosgr/Upscaler/blob/da73b47506b4e795e3d440f5ddbcb405a8728552/4xNomosWebPhoto_RealPLKSR.pth), plus the pinned [DSNN-DeAI-Nodes stack](https://github.com/simbo1005/DSNN-DeAI-Nodes/tree/629260c26e2dc8e6d65844062bd8f729a0f78024). Vintage, Radiance, LC Lens and Bond are installed as ordinary sibling packages. The reviewed post-install step applies your exact Bond/camera overrides and GPU performance helper after protected dependency installation, without reinstalling Torch or SageAttention. ExifTool uses `libimage-exiftool-perl`. Existing workflow JSONs and generation settings are unchanged.

New instances obtain these source/catalog changes through automatic launcher updates. On an existing instance, update/restart the launcher, refresh the page and run SNN KRAST setup again; setup restarts ComfyUI to load the new nodes. No new base image is required for this change.

## China / restricted-network mirror mode

The **Use mirror** switch above the workflow tiles applies to workflow downloads, custom model links and custom node installation. It is off by default, is saved server-side in `/workspace/.dsnn/network.json`, and cannot change during an active installer/download queue. Turning it off restores the existing transfer path. SHA256/size checks, installed filenames, node commit pins and generation settings are unchanged.

- **Hugging Face:** defaults to [hf-mirror.com](https://hf-mirror.com/), using the same `hf download` CLI. Mirror mode sets `HF_ENDPOINT` and disables Xet CAS transfers so the client does not rely on blocked Xet hosts. Direct mode retains its existing Xet high-performance settings.
- **GitHub:** defaults to the [GH-Proxy service](https://gh-proxy.com/en/docs/quick-start), for clone/fetch, raw/release files, launcher bootstrap and the reviewed LC Vision wheel installer. Git rewrites live only in installer subprocess environments; origins, global Git configuration and pinned commits remain unchanged.
- **KRAST bundled nodes:** the tiny immutable Docker layer uses the service's public registry mirror, retaining its layer and per-file SHA256 verification.
- **Civitai:** the grabber first searches its catalog for a Hugging Face copy with exactly the same full SHA256 and size. Otherwise, configure a mirror map or a trusted Civitai endpoint. There is **no verified universal Civitai mirror supplied by default**. A file without a matching copy or configured endpoint is reported clearly; it is not silently downloaded from another model/version.

Template/environment options:

```text
DSNN_USE_MIRROR=1
DSNN_HF_MIRROR=https://hf-mirror.com
DSNN_GITHUB_MIRROR=https://gh-proxy.org
DSNN_REGISTRY_MIRROR=https://gh-proxy.org/v2/docker
```

`DSNN_USE_MIRROR=1` enables mirror mode before the first UI load, including GitHub bootstrap. The saved UI choice takes precedence on later starts. Use the newly baked mirror-capable image on a fresh China instance; an older image cannot fetch this update if its original GitHub bootstrap is blocked.

For a Civitai file that you have copied byte-for-byte to HF, put a JSON object in `/workspace/.dsnn/mirror-map.json` (or set `DSNN_MIRROR_MAP` to another local JSON path):

```json
{
  "FULL_ORIGINAL_SHA256": "https://huggingface.co/OWNER/REPO/resolve/COMMIT/FILENAME.safetensors"
}
```

Original Civitai catalog URLs can also be used as keys. Catalog downloads retain their original filename, expected size and SHA256 when using the alternative. To use an API-compatible Civitai proxy instead, set `DSNN_CIVITAI_MIRROR=https://YOUR_TRUSTED_HOST`; original `/api/download/models/...` paths and `fileId` parameters are appended.

By default the app does not send HF/Civitai access tokens to third-party mirrors, including tokens cached by the HF CLI. Public copies work without them. For private/gated downloads through a mirror you trust, explicitly set `DSNN_MIRROR_SEND_TOKENS=1`; that forwards the applicable HF/Civitai credentials to the selected mirror. GitHub bootstrap/proxy downloads are public-only and do not forward your GitHub token. Mirrors do not grant access to gated models.

The switch affects new download requests immediately. Restart ComfyUI to apply the HF endpoint to node-initiated automatic downloads; normal workflow setup already restarts it. Node code that hardcodes other download servers, PyPI/apt availability, GHCR image pulling before the app starts, and regional mirror reachability are separate dependencies. Local checks verify routing and small public files, not China bandwidth or GPU generation.

## Openjutsu-Genjutsu Testing

The new card installs the [OpenJutsu web app](https://github.com/D3voz/openjutsu/tree/7fe118bb5a61fcfac0148e1bfea3dd29884dbf26)
and ComfyUI API graphs. It uses the native SageAttention 2.2 image, pins a compatible
ComfyUI revision and restarts ComfyUI. Use a fresh instance to avoid interrupting jobs or
changing an existing ComfyUI checkout. Keep `LAUNCHER_AUTO_UPDATE=1` and
`LAUNCHER_GITHUB_REF=main`. Budget 81.1 GB for default weights or 95.7 GB with all
options, plus space for ComfyUI, dependencies, temporary files, source videos and outputs.

1. Expose **HTTP 3036** in the RunPod template. The launcher links to the RunPod HTTPS proxy. Keep the local API proxy on 127.0.0.1:8189 private.
2. Set `HF_TOKEN` in the template after accepting [FLUX.3 Klein](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)
   access. For the optional [Ideogram 4.6 editor](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)
   request access with the same account. Model licenses apply separately.
3. Leave `OPENJUTSU_PASSWORD` unset for one-click access. Click **Install selected**
   and then **OpenJutsu** in the same browser. Allow cookies on both sites. The browser
   sends a single-use ticket valid for 60 seconds. Opening port 3036 directly works
   after this handoff. No password file is created or read. Keep the launcher itself
   private, as the browser starting the installation is trusted. Use HTTPS on both ports.
4. To use different browsers, opt into password login by setting `OPENJUTSU_PASSWORD`
   to 12 or more characters in the template. The username in that mode is `openjutsu`.
   If you lose the installing browser's cookies, restart the launcher and run setup again.
   Go to **Object swap → From picture** and review the
   prepared image before rendering. In ComfyUI open the Openjutsu-Genjutsu Testing
   workflow folder, select an editable JSON graph and choose your own input media.
   The launcher uses the running server's node definitions to build 14 editable
   canvases, or 17 with Ideogram. API templates stay in the app's exports folder.
   Running setup again replaces unchanged legacy API copies in the sidebar and
   preserves edited files. Some utility graphs are individual stages of the web app.
5. The web services run with the launcher. After a container restart, select the
   same options and install again to verify existing files and restart the services.
   The compiled web app is reused for the same version.

FLUX.3, the original decoder and Metric3D Small are the defaults. The web app offers
these changes in **From picture** when the corresponding resources are selected.

- Ideogram 4.6 uses Magic Prompt, the original Qwen encoder for conditioning,
  reference latents and Snapback. FLUX.3 remains available.
- [Steppe](https://github.com/tensorforger/ComfyUI-Steppe) can translate the preview
  latent to AyVAE. It can change fine details. H3 can upscale 2×, raise 24 to 48 fps
  or combine both. Tiled decode still needs extra memory. Temporal output is roughly
  0.1 seconds shorter due to H3's frame grid.
- [FastForks 0.5](https://github.com/kleinicke/fastforks/tree/v0.5.0) is optional for
  Metric3D Large motion normals. Select it in the grabber, then choose it under
  **Motion guide**. It changes the guidance model. Check the original Metric3D
  weight terms before any commercial use. Speed depends on hardware and clip size.
- SolarRenderer offers an optional pair of Rank 64 LoRAs.
- H3 attention defaults to SageAttention 2.2. PyTorch SDPA is available for comparison.
  Sol-Attn and Spark-Attn are experimental sparse options. They can change results and
  fall back to dense attention for unsupported layers or short sequences.

## ComfyUI Manager in the CUDA 13 runtime

MiniMax H3 Motion Control, MiniMax H3 V2, DarkDesire H3 and Krea2 Pro
share ComfyUI Manager 4.6. Setup installs Manager in their own Python
environment and checks the Manager API before reporting that ComfyUI is ready.
Manager uses the existing ComfyUI port and the isolated runtime's custom nodes.

On an older installation, restart the launcher with automatic updates enabled.
Select the same tile and resources, then click **Install Selected** once.
Existing valid model files are reused. After setup, hard-refresh ComfyUI
and click **Extensions** in the sidebar to open **Nodes Manager**.

The grabber installs Viggle Remake directly from the pinned Hugging Face
source. Manager may omit it from the installed list or flag it as an invalid
installation because it has no Git or registry metadata. Keep that copy.
The grabber verifies all four Remake nodes in ComfyUI after startup.

## December pipeline additions

For the new 10sorlabs motion workflow, install **MiniMax H3 Motion Control**.
It uses the isolated CUDA 13 runtime and requires an NVIDIA 580+ driver and
a grabber image with the runtime bridge. Keep all nine model files selected
(about 68.1 GB). The launcher downloads them from Hugging Face, including a
hash-matched copy of REDGPT. It fetches only the two pinned Viggle source files
and verifies the four Remake nodes plus Video Helper Suite after restarting ComfyUI.
Load your motion workflow in that ComfyUI session. The upstream tile provides
resources, not a workflow JSON. The older WAN tiles remain available.

**MiniMax H3 V2** adds two LoRAs. **KRAST** includes the upstream advanced
sampler and uses the existing Hugging Face dataset for KRAST Raw. Keep using
**SNN KRAST** for the customized stack. **Krea 2 Community** installs the
[editable upstream workflow](https://github.com/10sorlabs/AI1-Model-Grabber/blob/de6f76a01546cd0ab77b8d4013ec1ee48719f2e9/workflows/10sorLabs_Krea2_Image_Community_Edition.json)
in ComfyUI's Workflows sidebar. User edits are preserved.
