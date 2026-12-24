# Runway API examples: Seedance 2.6, Kling 4.0 and Gen-4.5 video (useapi.net)

Node.js examples for the [Runway API](https://useapi.net/docs/api-runwayml-v1?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api). They make Runway videos and images on your own [Runway subscription](https://runway.com/pricing): Standard $15 a month, Pro $35, Max $95 or Team $69 for each seat (as of December 2026). A video costs the same credits as in the Runway app, and you need no Runway developer account. useapi.net is a third-party service, not affiliated with Runway.

[![A fox in a green coat serves tea at a night market stall under paper lanterns, a frame of a Kling 4.0 video made with the Runway API](https://media.useapi.net/blog/2026-12-23-runway-21-models/fox-tea-stall-kling-4.0-720p-poster.jpg)](https://useapi.net/blog/261223r?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api)

*Kling 4.0 on Runway, made from a text prompt through this API. [See the video, its prompt and samples of the other new models](https://useapi.net/blog/261223r?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api).*

## New in December 2026

- **December 24:** [change one part of a picture](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#change-one-part-of-a-picture) with a mask, on Nano Banana 3, Ideogram 4.6 and FLUX 3.1 Image.
- **December 24:** [reference images](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#reference-images-instead-of-a-first-frame) of a person, product or place on Veo 3.1 and Grok Imagine 1.5 videos. FLUX 3 and Seedance 2.0 now make 4K videos.
- **December 23:** new video models: Kling 4.0, Kling 4.5, Gemini Omni 1.2 Flash, LTX-2.5 and more. Aleph 2.0 and FLUX Video Edit [change a video you already have](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#edit-or-extend-a-video). The [new image models](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) are Nano Banana 3, GPT Image 2.6, Seedream 5.5, Ideogram 4.6 and more.
- **December 22:** [Seedance 2.6 and Seedance 2.6 Flash](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models): videos of up to 30 seconds with sound, up to 4K on Seedance 2.6.

## Models and features

These models run on Runway's Standard and higher plans. **Explore Mode** makes a video, an image or an upscale without credits. For videos and images it needs Runway's [Unlimited plan](https://help.runwayml.com/hc/en-us/articles/18053095835795-Unlimited-plan-details). [Prices](https://useapi.net/prices?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#services=runwayml) shows what each model costs on every plan.

### Video

All of them run on one call, [POST /videos/create](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api). The [Runway API page](https://useapi.net/docs/api-runwayml-v1?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) lists every length, size and shape.

| Model | What it does | Explore Mode |
|---|---|---|
| [Kling 4.0](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `kling-4.0` | 3 to 30 seconds in up to 4K, always with sound. From text, a first and last frame or references. Also edits a video | at 720p |
| [Kling 4.5](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `kling-4.5` | 3 to 45 seconds in 480p or 1080p, always with sound. From text or a first and last frame. Makes [cheaper drafts](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#drafts) first | yes |
| [Aleph 2.0](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#edit-or-extend-a-video) `aleph-2` | Edits a video of 2 to 30 seconds from a prompt | yes |
| [FLUX Video Edit](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#edit-or-extend-a-video) `flux-video-edit` | Edits a video of up to 15 seconds from a prompt | yes |
| [Gemini Omni 1.2 Flash](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `gemini-omni-1.2-flash` | 3 to 15 seconds in up to 4K, always with sound. Also edits or extends a video | no |
| [FLUX 3.1](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `flux-3.1` | 5 to 20 seconds in up to 4K, from text, a first frame or references | yes |
| [LTX-2.5 Pro and Fast](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#a-video-that-follows-a-sound) `ltx-2.5-pro`, `ltx-2.5-fast` | Up to 10 seconds on Pro and 20 on Fast. Also makes a video that follows your voice recording or song | yes |
| [Seedance 2.5 Flash](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `seedance-2-5-flash` | 4 to 30 seconds in 480p or 720p. Also edits or extends a video | yes |
| [MiniMax H3 Lite](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `minimax-h3-lite` | 4 to 15 seconds in 480p or 768p, from text, frames or references | yes |
| [Grok Imagine 1.5 Lite](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `grok-imagine-1.5-lite` | 1 to 15 seconds in up to 1080p, always with sound, from text or a first frame | yes |
| [Seedance 2.6](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `seedance-2-6` | 4 to 30 seconds in up to 4K with sound, up to 50 reference files. Also edits or extends a video | at 720p |
| [Seedance 2.6 Flash](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `seedance-2-6-flash` | The same in up to 1080p, with up to 20 reference files, for less than half the credits | at 720p |
| [Seedance 2.5](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `seedance-2-5` | 4 to 30 seconds in up to 4K, up to 50 reference files. 1080p and 4K work only on accounts where Runway has turned them on. Also edits or extends a video | at 480p or 720p |
| [Seedance 2.0](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models), 2.0 Fast and 2.0 Mini `seedance-2`, `seedance-2-fast`, `seedance-2-mini` | 4 to 15 seconds, on Seedance 2.0 in up to 4K. Like the other Seedance models on Runway, it accepts photos of real people | at 480p or 720p |
| [Wan 3.0](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) and Wan 3.0 Prime `wan-3.0`, `wan-3.0-prime` | 2 to 30 seconds in up to 1080p, from text, frames or references | yes |
| [MiniMax H3](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) and MiniMax H3 Max `minimax-h3`, `minimax-h3-max` | 5 to 15 seconds, up to 2K on MiniMax H3 | yes |
| [FLUX 3](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `flux-3` | 5 to 20 seconds in up to 4K. Also extends a video | yes |
| [Gen-4.5](https://useapi.net/docs/api-runwayml-v1/post-runwayml-gen4_5-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) `gen4.5` | Runway's own model: 2 to 10 seconds, from text or a first frame | yes |
| [Gen-4](https://useapi.net/docs/api-runwayml-v1/post-runwayml-gen4-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) and [Gen-4 Turbo](https://useapi.net/docs/api-runwayml-v1/post-runwayml-gen4turbo-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) `gen4`, `gen4-turbo` | 5 or 10 seconds in 720p from a first frame. Turbo usually needs 1 to 2 minutes | yes |
| [Kling O3](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#several-shots-in-one-video) `kling-o3-4k`, `kling-o3-pro`, `kling-o3-standard` | Up to 15 seconds, with up to 6 shots in one video | Pro and Standard, not 4K |
| [Kling 3.0](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#several-shots-in-one-video) and Kling 2.6 `kling-3.0-pro`, `kling-3.0-standard`, `kling-2.6-pro`, `kling-2.6-i2v` | 3 to 15 seconds and up to 5 shots on Kling 3.0, 5 or 10 seconds on Kling 2.6 | yes |
| [Kling 3.0 Motion Control](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#move-a-character-like-a-person-in-a-video) `kling-3.0-motion-control` | Moves the character in your image like the person in your video | yes |
| [Veo 3.1](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `veo-3.1` | 4, 6 or 8 seconds in 720p or 1080p, from text, a first and last frame or up to 3 reference images | no |
| [Grok Imagine 1.5](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models), HappyHorse 1.0 and Wan 2.6 Flash `grok-imagine-1.5`, `happyhorse-1.0`, `wan-2.6-flash` | Up to 15 seconds from a first frame. Grok Imagine and HappyHorse also from text. Grok Imagine takes up to 7 reference images and goes up to 1080p | yes |

### Images

All of them run on [POST /images/create](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api), except Frames.

| Model | What it does | Explore Mode |
|---|---|---|
| [Nano Banana 3](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `nano-banana-3` | Images in 1K to 8K, with up to 14 reference images. Also changes one part of a picture | yes |
| [GPT Image 2.6](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) Sunburst and Flare `gpt-image-2.6-sunburst`, `gpt-image-2.6-flare` | 1K to 4K, up to 16 reference images, transparent background on request | yes |
| [Seedream 5.5](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `seedream-5.5` | 1K to 4K, up to 10 reference images | yes |
| [Ideogram 4.6](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `ideogram-4.6` | 2K or 4K, up to 5 reference images. Also changes one part of a picture | yes |
| [MAI Image 2.7](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `mai-image-2.7` | 1K or 2K, up to 5 reference images | yes |
| [FLUX 3.1 Image](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) and FLUX 3 Image `flux-3.1`, `flux-3` | FLUX 3.1 makes images of 1 to 16 megapixels and also changes one part of a picture. FLUX 3 makes up to 4K | no |
| [Recraft V4.1](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) Vector and Flash `recraft-v4.1-vector`, `recraft-v4.1-flash` | Vector makes an SVG file | no |
| [FIBO 1.5](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `fibo-1.5` | 1 or 4 megapixels, with one reference image | no |
| [Nano Banana Pro, 2, 2 Lite and Nano Banana](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) `nano-banana-pro`, `nano-banana-2`, `nano-banana-2-lite`, `nano-banana` | Pro and 2 make up to 4K, with up to 14 reference images | yes |
| [GPT Image 2](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models), Seedream 5, FLUX.2 Max and FLUX.2 Klein `gpt-image-2`, `seedream-5`, `flux-2-max`, `flux-2-klein` | Up to 4K on GPT Image 2 and FLUX.2 Max. GPT Image 2 takes up to 16 reference images and makes up to 10 images in one request | yes |
| [Gen-4 Image](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#models) and Gen-4 Turbo Image `gen4`, `gen4-turbo` | Runway's own images, with up to 3 reference images | yes |
| [Frames](https://useapi.net/docs/api-runwayml-v1/post-runwayml-frames-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) | Runway's older image model, known for its strong styles | yes |

### More features

| Feature | What it does |
|---|---|
| [Change one part of a picture](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#change-one-part-of-a-picture) (inpainting) | You send a picture and a mask, and only the white part of the mask changes. Works on Nano Banana 3, Ideogram 4.6 and FLUX 3.1 Image |
| [Act-Two](https://useapi.net/docs/api-runwayml-v1/post-runwayml-gen4-act-two?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) | Moves a character like the person in your video |
| [Act-Two voice swap](https://useapi.net/docs/api-runwayml-v1/post-runwayml-gen4-act-two-voice?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) | Replaces the voice in a video with one of Runway's voices |
| [Lip sync](https://useapi.net/docs/api-runwayml-v1/post-runwayml-lipsync-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) | Makes a face in an image or a video speak your recording, or your text with an AI voice. The voices speak more than 28 languages |
| [4K video upscale](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-upscale?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) | Makes a 4K copy of any video of up to 40 seconds with Topaz AI. It costs 2 credits a second, and none with `exploreMode` on Runway's Pro, Max, Team and Unlimited plans |
| [Image to prompt](https://useapi.net/docs/api-runwayml-v1/get-runwayml-frames-describe?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) | Turns an image into a detailed prompt, without credits, on a free Runway account too |
| [Webhooks](https://useapi.net/docs/api-runwayml-v1/get-runwayml-tasks-taskId?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) | Every job can send its result to your `replyUrl`, or to the address you saved once in your useapi.net account |
| [Team workspace](https://useapi.net/docs/api-runwayml-v1/post-runwayml-accounts-email?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#use-a-team-workspace) | Uses the credits of a paid Runway Team |

### Change one part of a picture

[![Before and after: a sea captain knits on his boat with a cat asleep on the ropes, and the same picture with a puffin in place of the cat, made with one mask through the Runway API](https://media.useapi.net/runwayml/2026-12-24-change-part-of-image-api/captain-puffin-before-after.jpg)](https://useapi.net/docs/articles/change-part-of-image-api?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api)

*One mask over the cat and one sentence: the puffin takes its place. [See the mask, the prompt and the results of all three models](https://useapi.net/docs/articles/change-part-of-image-api?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api).*

## Examples

Each example reads a list of prompts from `prompts.json`, sends them, waits for each result and downloads it.

| Example | What it does | Tutorial |
|---|---|---|
| [`video/`](./video) | Makes a batch of videos from text or images with Gen-4.5 or another model you name for each prompt | [How to Generate Runway Gen Videos via API](https://useapi.net/docs/articles/runway-bash?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) |
| [`frames/`](./frames) | Makes a batch of Frames images, with up to three reference images (`@IMG_1` to `@IMG_3`) | [How to Batch-Generate Images with Runway Frames via API](https://useapi.net/docs/articles/runway-frames-script?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) |

## Quick start

You need three things:

- [Node.js](https://nodejs.org) v21 or newer. There is nothing else to install.
- A useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api). One [$15/month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) covers every useapi.net API and 3 Runway accounts. Each extra $10 a month adds 3 more.
- A connected [Runway account](https://useapi.net/docs/start-here/setup-runwayml?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api).

```bash
git clone https://github.com/useapi/runway-api.git
cd runway-api/video
node ./runwayml.mjs <API_TOKEN> <EMAIL>
```

`API_TOKEN` is your useapi.net token and `EMAIL` is the email of your connected Runway account. Put your own prompts in the `prompts.json` of each folder. [POST /videos/create](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) and [POST /frames/create](https://useapi.net/docs/api-runwayml-v1/post-runwayml-frames-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) explain every parameter.

In your own code you can leave out `email`. Each job then goes to one of your Runway accounts that has room for it.

## MCP server

[![Runway MCP connector](https://glama.ai/mcp/connectors/net.useapi/runwayml/badges/score.svg)](https://glama.ai/mcp/connectors/net.useapi/runwayml)

useapi.net also runs a hosted [Model Context Protocol](https://modelcontextprotocol.io) server for Runway, so an AI assistant such as the Claude app, ChatGPT, Claude Code, Cursor or VS Code Copilot can use it on your Runway accounts. It has 24 tools. They make videos with every video model above, among them Seedance 2.6, Kling 4.0, Gen-4.5 and Veo 3.1, and images with every image model. They also run Act-Two, voice swap, lip sync, 4K upscales and image descriptions, and manage your files and tasks. Every tool that makes a video or an image takes `exploreMode`. Nothing to install or run locally.

- Endpoint: `https://api.useapi.net/v1/runwayml/mcp`
- Transport: Streamable HTTP
- Authorization: your useapi.net API token in the `Authorization: Bearer …` header, and an account connected with the [Runway setup](https://useapi.net/docs/start-here/setup-runwayml?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api). The Claude app and ChatGPT sign in with OAuth instead.
- Listed in the official MCP Registry as `net.useapi/runwayml`

Claude Code:

```bash
claude mcp add --transport http useapi-runwayml https://api.useapi.net/v1/runwayml/mcp --header "Authorization: Bearer YOUR_API_TOKEN"
```

Cursor, VS Code, Windsurf, the Claude app, ChatGPT and the full tool list: [Runway MCP server docs](https://useapi.net/docs/api-runwayml-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api). useapi.net is a third-party API, not affiliated with Runway.

## Use with Claude Code

This repo is also a Claude Code plugin marketplace. The plugin adds the hosted Runway MCP server, and reads your token from the `USEAPI_TOKEN` environment variable, so set it before you start Claude Code:

```bash
export USEAPI_TOKEN=user:12345-...      # your useapi.net API token
```

Then, inside Claude Code:

```
/plugin marketplace add useapi/runway-api
/plugin install runway@useapi-runway
```

On Claude Code 2.1.275 or later, `/plugin install runway --marketplace useapi/runway-api` does both in one step. Run `/mcp` to check that `useapi-runwayml` is connected.

## Use with Gemini CLI

This repo is also a Gemini CLI extension with the same MCP server:

```bash
gemini extensions install https://github.com/useapi/runway-api
```

The install asks for your useapi.net API token and keeps it in the system keychain. Change it later with `gemini extensions config useapi-runway`, and check the connection with `gemini mcp list`.

## Common questions

<!-- Follows useapi.net/docs/api-runwayml-v1, /post-runwayml-videos-create, /post-runwayml-videos-upscale and /mcp, read 2026-12-23. Official prices: https://docs.dev.runwayml.com/guides/pricing/ ($0.01 a credit, Gen-4.5 $0.12 a second), as on the overview. Max yearly: $76 a month, $0.008 a credit, Gen-4.5 $0.096 a second. Not sold by the developer API, as on the overview: Gen-4 video, FLUX 3, Frames, Lip Sync, Kling 3.0 Motion Control, image descriptions. The useapi.net subscription is never added into a comparison. -->
<!-- The MCP answer follows useapi.net/docs/api-runwayml-v1/mcp (_includes/runway/mcp-vs-official.md in the docs repo), read 2026-12-23. -->

### Is there a Runway API?

Yes, through useapi.net it runs on the Runway subscription you already have. You get Gen-4 video, FLUX 3, Frames, lip sync and Kling 3.0 Motion Control, which Runway's own [developer API](https://docs.dev.runwayml.com/guides/pricing/) doesn't sell (as of December 2026).

### How much does the Runway API cost?

Through useapi.net, a second of Gen-4.5 video costs $0.096 on Runway Max billed yearly. Runway's [developer API](https://docs.dev.runwayml.com/guides/pricing/) charges $0.12 (as of December 2026). Each video uses the monthly credits of your Runway plan. The useapi.net [subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) is $15 a month on top. [Prices](https://useapi.net/prices?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#services=runwayml) has every model on every plan. The [price calculator](https://useapi.net/prices?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#calculator) works out the cost of your own request.

### Can I use Seedance 2.6 and Kling 4.0 through the Runway API?

Yes, through useapi.net both run on your Runway Standard plan or higher. Set `model` to `seedance-2-6` or `kling-4.0` on [POST /videos/create](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api). On Runway's Unlimited plan both make 720p videos without credits in Explore Mode. Seedance on Runway also accepts photos of real people.

### Can I make Runway videos without spending credits?

Yes, through useapi.net with `exploreMode` set to `true`, if your account has Runway's Unlimited plan. Most video models have it. Gemini Omni 1.2 Flash, Veo 3.1 and Kling O3 4K do not. Kling 4.0 and Seedance 2.6 run at 720p in it. A [4K upscale](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-upscale?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#explore-mode) needs no credits on Pro, Max and Team either. These jobs wait behind the paid ones, so they take longer.

### Is there a Runway image-to-video API?

Yes, through useapi.net, with Gen-4.5, Gen-4, Seedance 2.6, Kling 4.0 and more in the same call. Upload the picture with [POST /assets](https://useapi.net/docs/api-runwayml-v1/post-runwayml-assets?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) and send its `assetId` to [POST /videos/create](https://useapi.net/docs/api-runwayml-v1/post-runwayml-videos-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#first-and-last-frame). The [`video/`](./video) example does both steps for you with Gen-4.5, Gen-4, Kling 3.0 and Veo 3.1. Runway's developer API doesn't sell Gen-4 video.

### Can I change one part of a picture through the Runway API?

Yes, through useapi.net with Nano Banana 3, Ideogram 4.6 or FLUX 3.1 Image. Send the picture as `imageAssetId1` and a black and white PNG of the same size as `maskAssetId` to [POST /images/create](https://useapi.net/docs/api-runwayml-v1/post-runwayml-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#change-one-part-of-a-picture). The white part changes the way your prompt says. A mask costs nothing extra.

### How do I get a Runway API key?

Through useapi.net you need no key from Runway. You use a useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) and connect your Runway account once with its email and password, as [Setup Runway](https://useapi.net/docs/start-here/setup-runwayml?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) shows. Create the Runway account with the email option, because an account made with Google, Apple or Single Sign-On has no password.

### Is there a Runway MCP server?

Yes, through useapi.net: a hosted [Runway MCP server](https://useapi.net/docs/api-runwayml-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) with 24 tools that shares the work between several Runway accounts. It has tools for Act-Two, lip sync, 4K upscales and your files, and takes Explore Mode. Runway's own [Runway MCP](https://runway.com/mcp) signs in with one account, and its page lists none of these ([comparison](https://useapi.net/docs/api-runwayml-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#useapinet-vs-runways-own-mcp-servers)).

More answers: [Runway API questions](https://useapi.net/docs/api-runwayml-v1?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#questions) and the [questions of the Runway tutorial](https://useapi.net/docs/articles/runway-bash?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api#frequently-asked-questions).

## Tutorials and videos

- [How to Change One Part of a Picture by API: One Mask, Three Models](https://useapi.net/docs/articles/change-part-of-image-api?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api): Nano Banana 3, Ideogram 4.6 and FLUX 3.1 with the same picture and mask
- [How to Generate Runway Gen Videos via API](https://useapi.net/docs/articles/runway-bash?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api): text to video and image to video, step by step
- [How to Batch-Generate Images with Runway Frames via API](https://useapi.net/docs/articles/runway-frames-script?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api): Frames images, styles and reference images
- [Runway: 21 New Models for Video and Images, Each with a Sample](https://useapi.net/blog/261223r?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api): every new model with its prompt, credits and time
- [Seedance 2.0 and 2.5 API Pricing: Every Route, Compared](https://useapi.net/docs/articles/seedance-2-api-pricing?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api): what Seedance costs on Runway and elsewhere
- [Sora 2 API Alternatives Compared, With Code](https://useapi.net/docs/articles/sora-2-api-alternatives?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api)
- [How to Create AI Music Videos via API](https://useapi.net/docs/articles/create-music-videos-via-api?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api): music, video and lip sync
- YouTube: [Noir Christmas, Runway Gen-4.5](https://www.youtube.com/watch?v=I8esy4sKMwo) and [Who is she? Runway Gen-4](https://youtube.com/shorts/R_P0dhahQAY)

More example repos: [seedance-2-api](https://github.com/useapi/seedance-2-api), [kling-api](https://github.com/useapi/kling-api) and [minimax-api](https://github.com/useapi/minimax-api).

## About useapi.net

[useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) is a third-party REST API for AI services. The Runway API works with your own [Runway subscription](https://runway.com/pricing). The [Runway API page](https://useapi.net/docs/api-runwayml-v1?utm_source=github.com&utm_medium=referral&utm_campaign=runway-api) has all calls, models and links.

Is Runway working right now? See the [status page](https://useapi.net/status?api=runwayml&utm_source=github.com&utm_medium=referral&utm_campaign=runway-api).

Ask questions on our [Discord Server](https://discord.gg/w28uK3cnmF) or [Telegram Channel](https://t.me/use_api). Guides and tutorials are on the [YouTube Channel](https://www.youtube.com/@useapi-net).

## License

The example code in this repository is released under the [MIT License](./LICENSE). It covers the example scripts only, not the useapi.net service or API.
