# Runway Gen video — Runway API batch generation (Node.js)

Batch-generate [Runway](https://runwayml.com) Gen-4.5 video, and video with Gen-4, Gen-4 Turbo, Seedance 2.6, Kling 4.0, Kling 4.5, Veo 3.1, FLUX 3.1, MiniMax H3 and other models on Runway, on your [Runway subscription](https://runway.com/pricing) through the [Runway API](https://useapi.net/docs/api-runwayml-v1?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api).

Full walkthrough: [How to Generate Runway Gen Videos via API](https://useapi.net/docs/articles/runway-bash?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api)

Videos made with this API, on YouTube: [Noir Christmas • Runway Gen-4.5](https://www.youtube.com/watch?v=I8esy4sKMwo) · [Who is she? • Runway Gen-4](https://youtube.com/shorts/R_P0dhahQAY)

`runwayml.mjs` reads prompts from `prompts.json`, uploads any start-frame (and, for models that support an end frame, last-frame) images via [`POST /assets`](https://useapi.net/docs/api-runwayml-v1/post-runwayml-assets?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api), submits each job to the unified [`POST /videos/create`](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) endpoint, polls [`GET /tasks/{taskId}`](https://useapi.net/docs/api-runwayml-v1/get-runwayml-tasks-taskId?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) until each task is final, and downloads every finished MP4.

## Prerequisites

- [Node.js](https://nodejs.org) v21 or newer (no dependencies to install — uses built-in `fetch`)
- A useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api)
- A connected [Runway account](https://useapi.net/docs/start-here/setup-runwayml?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) email

## Usage

```bash
node ./runwayml.mjs <API_TOKEN> <EMAIL> [PROMPTS_FILE]
```

`PROMPTS_FILE` defaults to `prompts.json`. The script looks the account up by email before submitting.

## Prompts

`prompts.json` is an array of prompt objects — `text_prompt` and/or a start/end image is required. The default model is `gen4.5` with a 5-second duration. Pick another model with the `model` field (`gen4.5`, `gen4`, `gen4-turbo`, plus models such as `seedance-2-6`, `kling-4.0`, `kling-4.5`, `veo-3.1` and `kling-3.0-pro`), and set a `duration` that model takes, for example 6 for `ltx-2.5-pro` or `veo-3.1`. For image-to-video set `firstImage` (start frame → `imageAssetId1`) to a local file path (`.png`, `.jpeg`, `.gif`; rename `.webp` to `.jpeg`) — it is uploaded for you. Models that support an end frame — `kling-3.0-pro`, `kling-3.0-standard`, `veo-3.1` — also accept `lastImage` (end frame → `imageAssetId2`). The Gen-4.x models (`gen4.5`, `gen4`, `gen4-turbo`) take a single start frame only. Newer models such as Kling 4.0 and Seedance 2.6 take their frames as `startFrameAssetId` and `endFrameAssetId`, which this script does not send: use them here from text, or see [First and last frame](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#first-and-last-frame). Every supported parameter is documented on [POST /videos/create](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api). Local image paths in `prompts.json` are inputs you supply — they are not included in this repo.

---

Support: [Discord](https://discord.gg/w28uK3cnmF) · [Telegram](https://t.me/use_api) · [YouTube](https://www.youtube.com/@useapi-net)
