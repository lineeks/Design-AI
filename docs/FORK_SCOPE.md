# Design AI — Fork Scope

Status: proposed, pending owner review.
Baseline: `lineeks/Design-AI` at `42bcbc2`, identical to `BerryUIKI/AI-Studio` main at fork time.

## Positioning

| | Berry AI Studio | Design AI |
| --- | --- | --- |
| Audience | AI creators building images | Designers delivering drawings |
| Form | Local engines and cloud, node-free canvas | Cloud only, one guided path |
| Job | Generate, inpaint, upscale anything | Turn a drawing into a presentable render |
| Platform | Windows desktop, portable runtime | Web-first, single user |

The two products share an execution core and diverge above it. Overlap in code is
expected; overlap in audience is not.

## Decision: cloud-only execution

Design AI does not install, host or supervise local inference engines.

Reasons:

1. The target user is a designer, not a GPU owner. A blocked first run is a lost user.
2. Managed engine installation, version drift and GPU support dominate the support
   surface of the upstream project and produce most of its unresolved acceptance gaps.
3. A cloud edit model produces a usable first render in seconds; a local install
   spends that budget on a download.

Consequence: `ComfyUI` and `Stable Diffusion WebUI` are out of scope for this fork.
Structured control that used to come from local ControlNet must be expressed through
prompting, reference images and the provider's own edit parameters.

## Removed in this fork

| Area | Path | LOC | Why it goes |
| --- | --- | --- | --- |
| Launcher and environment manager | `launcher/` | 1,294 | Exists only to install and supervise local engines |
| Engine manager | `backend/app/runtime/engine_manager.py` | 751 | Local install, lifecycle, diagnostics |
| Engine service | `backend/app/core/engine_service.py` | 52 | Engine status surface |
| Hub inventory | `backend/app/core/hub_inventory.py` | 27 | Local model catalogue |
| Model validation | `backend/app/core/model_validation.py` | 123 | Local checkpoint inspection |
| ComfyUI runner | `backend/app/runners/comfy_runner.py` | 353 | Local engine adapter |
| WebUI runner | `backend/app/runners/webui_runner.py` | 316 | Local engine adapter |
| Custom worker | `backend/app/runners/custom_worker.py` | 140 | Local worker bridge |
| Packaging scripts | `scripts/package-windows-release.ps1`, `scripts/test-standalone-python.ps1` | 1,152 | Portable runtime packaging |

Roughly 4,200 lines leave the backend, launcher and scripts. Frontend views that only
exist to configure engines, models and installations are removed with them.

## Kept

- Infinite canvas, selection-driven actions, creation dock.
- DAG runner, deterministic cache, task lifecycle, cancellation.
- Projects, assets, generation history, export.
- Inpainting with mask authoring.
- Cloud runners: `api_runner`, `volcengine_runner`, `creative_runner`.
- BYOK credentials, provider broker, custom provider endpoints.
- `workflow_catalog` entries reached over HTTP only.

## Deferred

Text-to-video, collaboration, billing, marketplace, batch rendering, PSD export,
non-Latin UI locales.

## Contract: shared core and product layer

Both repositories must stay mergeable. Files are assigned to exactly one of two zones.

Shared core — `backend/app/core`, `backend/app/nodes`, `backend/app/runners` (cloud
only), `backend/app/schemas`, `frontend/src/components/canvas`, `frontend/src/api`:

- Do not fork behaviour here without a matching upstream change.
- A fix discovered here is either raised upstream first or back-ported immediately.
- Naming inside these files stays as upstream, including internal symbols.

Product layer — `docs/`, `frontend/src/i18n`, recipes, prompt templates, presets,
onboarding copy, branding:

- Free to diverge. This is where Design AI earns its difference.

Rule of thumb: if a change would make `git merge upstream/main` conflict, it belongs
upstream, not here.

## Identity rename

| Item | Before | After | Status |
| --- | --- | --- | --- |
| App data directory | `%LOCALAPPDATA%\BerryAIStudio` | `%LOCALAPPDATA%\DesignAI` | done |
| Bundle identifier | `com.berry.aistudio` | `ai.lineeks.designai` | done |
| Package name | `Berry AI Studio` | `DesignAI` | done |
| Window title | `Berry AI Studio` | `Design AI` | done |
| Single-instance mutex | `Global\BerryAIStudioLauncherMutex` | removed with `launcher/` | pending scope cut |
| Data directory override | `BERRY_DATA_DIR` | `DESIGN_AI_DATA_DIR` | deferred |

The data directory is the item that causes real damage when shared: both products would
write projects, credentials and model indexes into the same folder and overwrite each
other.

The mutex is left untouched because `launcher/` is deleted in the next change, which
removes the mutex with it. Until that lands, the two applications must not run at the
same time on one machine.

The environment variable is an internal knob rather than a correctness issue, and
renaming it touches thirteen files including CI and the test fixtures, so it is tracked
as a separate cleanup rather than riding along with the identity change.

## Open questions

1. Which provider is the reference path for the first recipe: Volcengine image edit,
   an OpenAI-compatible endpoint, or a self-hosted gateway?
2. Does the first release keep upscaling, or is a larger source image enough?
3. Name and exact inputs of the first recipe (`arch_render` is a placeholder).
