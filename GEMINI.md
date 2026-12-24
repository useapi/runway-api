# Runway via useapi.net

This extension connects the hosted useapi.net Runway MCP server (`useapi-runwayml`, 24 tools). The tools make video with Seedance 2.6, Kling 4.0, Gen-4.5, Veo 3.1 and the other models on Runway, edit video with Aleph 2.0, animate characters with Act-Two, swap voices and lip sync, make images with Nano Banana 3, GPT Image 2.6 and Frames, upscale video to 4K and manage assets and tasks, on the user's own Runway accounts.

- Endpoint: https://api.useapi.net/v1/runwayml/mcp (Streamable HTTP), authorized with the user's useapi.net API token in `USEAPI_TOKEN`.
- Before the tools work, the user needs a useapi.net API token (https://useapi.net/docs/start-here/setup-useapi) and an account connected at https://useapi.net/docs/start-here/setup-runwayml.
- If a tool returns 401, ask the user to check `USEAPI_TOKEN` (`gemini extensions config useapi-runway`). If it says no account is configured, point them to the setup page above.
- Generations spend the credits of the user's Runway account (`runway_get_features` shows what is left), except with `exploreMode: true`. That needs Runway's Unlimited plan and works on most models. 4K upscales run without credits on Runway's Pro, Max and Team plans too. Ask before starting paid jobs, and report task status and links when they finish.
- Full tool list and limits: https://useapi.net/docs/api-runwayml-v1/mcp

useapi.net is a paid third-party API service ($15/month, covers every useapi.net API), not affiliated with Runway.
