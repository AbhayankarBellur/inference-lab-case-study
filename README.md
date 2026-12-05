# Inference Lab — GitHub Pages Case Study

A static, Excalidraw-inspired whiteboard-style, single-page technical case study documenting a local GPU-backed SLM inference platform built with WSL2, vLLM, Qwen2.5-1.5B-Instruct-AWQ, Docker, kind Kubernetes, FastAPI, Prometheus and Windows/WSL LAN forwarding.

## Preview locally

Open `index.html` in a modern browser. Mermaid diagrams load from jsDelivr, so an internet connection is required for diagram rendering. The rest of the page is static HTML/CSS/JS.

## Add your screenshots

Place actual project screenshots in `assets/screenshots/` using the filenames below. The gallery displays only the screenshot files you add; empty slots remain labelled placeholders until you replace them.

- `01-wsl-gpu-environment.png`
- `02-vllm-model-loading.png`
- `03-docker-engine.png`
- `04-kind-cluster.png`
- `05-kubernetes-system-pods.png`
- `06-network-connectivity.png`
- `07-gateway-docker-build.png`
- `08-gateway-deployment.png`
- `09-gateway-health-checks.png`
- `10-inference-response.png`
- `11-prometheus-metrics.png`
- `12-gpu-utilization.png`
- `13-windows-port-forward.png`
- `14-phone-inference.png`
- `15-lifecycle-operations.png`

Only publish screenshots you own and have reviewed for secrets, tokens, private IPs you do not want public, account identifiers and personal paths.

## Publish with GitHub Pages

1. Create a public repository named `inference-lab-case-study`.
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages deployment. The site URL will be `https://YOUR-USERNAME.github.io/inference-lab-case-study/`.

A GitHub Actions workflow is also included in `.github/workflows/pages.yml` for deployment through Actions. If using it, select **GitHub Actions** as the Pages build and deployment source in repository settings.

## Before publishing — personalize these items

- Add real screenshots to the screenshot folder.
- Confirm that the project description and all claims match the final state of your repository.
- The current page intentionally does not claim formal automated draining, public production readiness, TLS/authentication, or verified concurrent-user capacity.

## Accuracy notes

The observed inference response in the project returned 43 prompt tokens and 94 completion tokens. Gateway counters after that request showed total requests = 1, active = 0, rejected = 0, failed = 0. These are captured observations, not a load benchmark. Earlier Tiny Inference Lab measurements on SmolLM2 are a separate project and are not presented as Qwen deployment performance.


## Interactive diagrams and evidence

Mermaid diagrams support mouse-wheel zoom, drag-to-pan, zoom buttons and reset-to-fit. The evidence gallery contains exactly the nine supplied screenshots.
