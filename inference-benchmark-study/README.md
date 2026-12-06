# Tiny Inference Lab — Workload & Serving Benchmark Study

A static, handwritten/Excalidraw-inspired GitHub Pages subpage documenting the four-workload inference benchmark study.

## Add to the existing GitHub Pages repository

Copy the entire `inference-benchmark-study/` folder into the root of the existing repository.

Expected structure:

```text
your-existing-repo/
├── index.html                 # existing inference platform case study
├── assets/
│   └── screenshots/           # existing platform screenshots
└── inference-benchmark-study/
    ├── index.html
    ├── README.md
    └── assets/
        └── screenshots/
            ├── 01-long-input-short-output.webp
            ├── 02-long-input-long-output.webp
            ├── 03-short-input-short-output.webp
            └── 04-short-input-long-output.webp
```

After pushing to the same branch used by GitHub Pages, the new page will be available at:

`https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/inference-benchmark-study/`

Replace the placeholders with the same username/repository path used by the existing site.

## Preview locally

Open `index.html` in a modern browser. Google Fonts are loaded from Google Fonts; the page itself and charts are self-contained and use vanilla HTML/CSS/JavaScript. No charting framework or build step is required.

## Measurement notes

- Model: Qwen2.5-1.5B-Instruct-AWQ
- vLLM: 0.34.0
- GPU: RTX 3050 Laptop, 6 GB
- Configured model context: 32,768 tokens
- vLLM KV cache reported: 83,968 tokens / 2.24 GiB
- Gateway cap: 32 concurrent requests; excess requests receive HTTP 429, no waiting queue.
- vLLM `--max-num-seqs`: 32
- Corrected long-context and short-context runs used prefix caching disabled.
- The first long-input/short-output screenshot is an earlier prefix-cached capture and is explicitly separated from the corrected no-prefix baseline.

The page distinguishes client-observed TTFT/latency from server-instrumented metrics. TPOT is derived as `1000 / decode_tokens_per_second`, not measured independently. The 32,768 context limit applies to prompt plus generated tokens. Gateway concurrency is admission control, not a verified capacity guarantee.
