# AI Image Generator and Editor

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-4285F4?style=flat-square&logo=google&logoColor=white)
![Cloudflare Workers AI](https://img.shields.io/badge/Cloudflare_Workers_AI-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)

A modern, conversational web application for generating and editing images directly in the browser. Powered by Google's **Gemini Nano Banana** image generation models (including `gemini-2.5-flash-image` and `gemini-nano-banana-3`) with optional support for free-tier **Cloudflare Workers AI** models (`FLUX.1`, `FLUX.2`, and `Leonardo`).

## Features

- **Conversational AI Interface** — Clean chatbot-style layout with session history, starter prompt cards, shimmer loading states, and Light/Dark themes.
- **Text-to-Image Generation** — Create images from natural language prompts with configurable aspect ratios (`1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3`, `4:5`, `5:4`, `21:9`) and output resolutions (where supported).
- **Multimodal Image Editing** — Attach, paste, or drag-and-drop up to **3 reference images** (`PNG`, `JPEG`, `WEBP`, `HEIC`, `HEIF`). Both the image data and editing instructions are sent together in the same Gemini API request.
- **One-Click Iterative Editing** — Click **Edit** on any generated or edited image to attach it straight back into the prompt box for follow-up refinements.
- **Full-Quality Downloads** — Downloads preserve the exact, uncompressed original binary image returned by the model with format, dimensions, and file size shown in the full-screen lightbox inspector.
- **Bring Your Own Key (Client-Side)** — API keys stay in your browser (memory by default, or optional `localStorage` persistence). No backend server required.

## Supported Models

| Provider | Model | Model ID | Image Editing | Output Resolutions |
| :--- | :--- | :--- | :---: | :--- |
| **Gemini API** | Nano Banana (2.5 Flash) | `gemini-2.5-flash-image` | Yes (up to 3) | Default (1K) |
| **Gemini API** | Nano Banana 2 Lite | `gemini-3.1-flash-lite-image` | Yes (up to 3) | 1K |
| **Gemini API** | Nano Banana 2 | `gemini-3.1-flash-image` | Yes (up to 3) | 0.5K, 1K, 2K, 4K |
| **Gemini API** | Nano Banana 2.1 | `gemini-nano-banana-2.1` | Yes (up to 3) | 1K, 2K, 4K |
| **Gemini API** | Nano Banana 3 *(Latest)* | `gemini-nano-banana-3` | Yes (up to 3) | 1K, 2K, 4K, 8K |
| **Gemini API** | Nano Banana Pro | `gemini-3-pro-image` | Yes (up to 3) | 1K, 2K, 4K |
| **Cloudflare Workers AI** | FLUX.1 [schnell] *(Free Tier)* | `@cf/black-forest-labs/flux-1-schnell` | Text-to-image | Default |
| **Cloudflare Workers AI** | FLUX.2 [dev] | `@cf/black-forest-labs/flux-2-dev` | Text-to-image | Default |
| **Cloudflare Workers AI** | FLUX.2 [klein] | `@cf/black-forest-labs/flux-2-klein` | Text-to-image | Default |
| **Cloudflare Workers AI** | Leonardo Lucid Origin | `@cf/leonardo/lucid-origin` | Text-to-image | Default |
| **Cloudflare Workers AI** | Leonardo Phoenix 1.0 | `@cf/leonardo/phoenix-1.0` | Text-to-image | Default |

## Quick Start

### Option 1: Open Live via GitHub Pages
Enable **Settings → Pages → Deploy from a branch (`main` / root)** in your GitHub repository to host `index.html` at:
```text
https://<your-username>.github.io/<your-repo-name>/
```

### Option 2: Run Locally
No build step or package installation is needed. Simply clone the repository and open `index.html` in any modern browser:
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
open index.html
```

## API Setup

1. **Gemini API** *(recommended for generation + image editing)*:
   - Create an API key in [Google AI Studio](https://aistudio.google.com/apikey).
   - Click **Add Gemini Key** in the app header, paste your key, and save.
2. **Cloudflare Workers AI** *(free daily allowance — 10,000 Neurons/day)*:
   - Copy your Account ID and create a Workers AI API token in the [Cloudflare Dashboard](https://dash.cloudflare.com/) (**Workers AI → Use REST API**).
   - Switch to a Cloudflare model in the dropdown and enter both values under the **Cloudflare Workers AI** tab in the API modal.
   - *Note:* Cloudflare's REST API typically requires a small Worker proxy to bypass browser CORS restrictions when called from a static frontend.

## Privacy & Security

- This app is 100% static client-side HTML, CSS, and JavaScript.
- API keys are never hardcoded or transmitted to any third-party backend—they are sent directly from your browser to the provider you select.

## Documentation

- [Gemini API Image Generation Documentation](https://ai.google.dev/gemini-api/docs/image-generation)
- [Cloudflare Workers AI Documentation](https://developers.cloudflare.com/workers-ai/)

## License

Licensed under the [MIT License](LICENSE).
