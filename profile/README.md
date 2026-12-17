# Spooky

**On-demand compute for AI agents and apps.**

Your agent can run on a 512 MB VM and still use 16 vCPUs to encode a video. Spooky starts a separate machine for FFmpeg when the job is ready and releases it when the encode finishes. You can keep your agent small and leave FFmpeg out of your deployment.

## What can your agent do?

| Ask your agent | Spooky runs | Your agent gets back |
| --- | --- | --- |
| What did we promise to deliver by Friday? | FFmpeg → Whisper | A transcript of the meeting |
| How many errors are in this report? | LibreOffice → PDF renderer → OCR | Text from the requested page |
| Will this video fit a vertical screen? | FFmpeg | Width, height, frame rate, and codec |

Each tool runs in an isolated microVM called an **Orb**. A **Context** schedules the steps and enforces the run’s budget. Orbs stream intermediate files directly to each other over a private network, so your agent never has to relay the extracted audio or rendered pages.

## Try the [file briefing agent](https://github.com/spookysh/examples)

The local demo requires Node.js 24.2 or newer and npm.

```sh
git clone https://github.com/spookysh/examples.git
cd examples
npm ci
npm run demo
```

Open the local link and select **Try a sample report**. The preview uses a scripted model and simulated tools, so you can explore the conversation without API keys.

For live runs, pick your host.

[Cloudflare Agents SDK](https://github.com/spookysh/examples/tree/main/agents/cloudflare-agents) · [Fly Sprites](https://github.com/spookysh/examples/tree/main/agents/fly-sprites) · [boat.dev](https://github.com/spookysh/examples/tree/main/agents/boat) · [Daytona](https://github.com/spookysh/examples/tree/main/agents/daytona) · [Vercel Sandbox](https://github.com/spookysh/examples/tree/main/agents/vercel-sandbox) · [Vercel Functions](https://github.com/spookysh/examples/tree/main/api)
