---
layout:     post
title:      "Generate Images and Video From an Omnigent Chat"
subtitle:   ""
description: "Connect a media MCP server to an Omnigent agent with one YAML file, then ask for images and short videos in plain language."
date:       2026-12-07
author:     "Yuan Tang"
tags:
    - Artificial Intelligence
    - Open Source
---

*Originally posted on [Omnigent Blog](https://omnigent.ai/blog/generate-images-and-video-with-mcp)*.

![A red paper boat on a lake at sunrise, next to a frame of the boat drifting across the lake](/img/inblog/generate-images-and-video-with-mcp.png)

The new `media` example agent turns a short request into an image or a five-second
video. It's all configuration, one agent file and one MCP file, so moving to another
media provider means editing YAML rather than writing code.

<video src="/img/inblog/generate-images-and-video-with-mcp-demo.mp4" poster="/img/inblog/generate-images-and-video-with-mcp-poster.png" autoplay loop muted playsinline aria-label="In the Omnigent web UI, a user picks the media agent and asks for an image of a red paper boat. The agent submits one job, polls for it, and replies with a link, expiry time and cost. The user then asks for a video in the same chat and gets a second link. The resulting image and video are shown after each reply." style="width: 100%; border-radius: 8px; margin: 1rem 0;"></video>

_Recorded in Omnigent 0.22.0 with parts sped up. The image and clip were downloaded
from the agent's links and edited in, and job IDs are masked._

It also shows a pattern you can reuse for any tool that is slow or costs money per
call:

1. Allowlist only the tools the agent needs.
2. Submit each job once, then poll for the result.
3. Ask before retrying a billed call.

## The pattern

### Allowlist the tools

The example uses [TensorScale](https://tensorscale.io/), which serves image and video
models through an MCP server. In the recording above, the image took about seven
seconds and cost $0.005, and the video took nine seconds and $0.04, so trying a few
prompts costs very little. Omnigent discovers the server from one file:

```yaml
# tools/mcp/tensorscale.yaml
name: tensorscale
transport: http
url: https://mcp.tensorscale.io/mcp
headers:
  Authorization: Bearer ${TENSORSCALE_API_KEY}
timeout: 280
tools: [list_resolutions, text_to_image, text_to_video, get_task_status]
```

The `tools` line limits the agent to four of the server's tools. TensorScale also
offers tools for things like canvas editing and account management, which this agent
doesn't need. Listing only the tools an agent uses keeps it focused and avoids
unexpected billed calls or sharing personal details.

### Submit once, poll, and ask before retrying

Media jobs are asynchronous: `text_to_image` returns a `task_id`, and
`get_task_status` returns the link. Every submission is billed, so the agent's prompt
spells out how to handle a job:

```text
For each request:
1. Submit it once. Generation is billed, and returns a task_id instead of media.
2. Call get_task_status with that task_id until it is completed or failed.
   Never resubmit a task that is still processing.
3. When it completes, reply with a Markdown link labeled "Open image" or
   "Open video", the expiry time and the cost. Copy the result URL exactly,
   including its query string. Remind the user to save the file before it expires.
4. If it fails, report the error and ask before trying again.
```

Polling the existing task means a slow job never turns into a second charge, and
asking before a retry leaves the user to decide whether a failure is worth paying for
again.

## Try it

The example runs on Claude, but nothing in it is Claude-specific. To try it on another
harness, add `--harness`, for example `--harness copilot`, or change **Harness** in
the agent's settings.

From a clone of the Omnigent repository, with a TensorScale API key:

```bash
read -rs TENSORSCALE_API_KEY && export TENSORSCALE_API_KEY
omnigent run examples/media/
```

Or install it straight from GitHub:

```bash
omnigent agent add https://github.com/omnigent-ai/omnigent/tree/main/examples/media
```

A GitHub install doesn't fill in `${TENSORSCALE_API_KEY}`, so add the key yourself.
In the web UI, open **Settings → Custom agents → media**. Under **MCP servers**, set
**Authorization** to **Replace**, enter `Bearer` followed by your key, and choose
**Save changes**.

Then ask for something:

> Make an image of a red paper boat on a calm lake at sunrise.

> Now make a video of the boat drifting across the lake.

Save each file promptly, because the links expire after 15 minutes. Results appear as
links rather than inline media, and the example can't save files to your workspace.

## Adapt it

- **Swap the provider.** Replace `tools/mcp/tensorscale.yaml` with another media MCP
  server, then update the tool names and defaults in the prompt.
- **Reuse the pattern.** The same three rules fit other slow or billed tools, such as
  long-running batch jobs or paid APIs: allowlist the tools, submit once and poll, and
  ask before retrying.

See the
[`media` example](https://github.com/omnigent-ai/omnigent/tree/main/examples/media)
for the full agent and notes on keeping the key safe, and
[MCP & Tools](https://omnigent.ai/docs/build/tools#mcp-servers) for how MCP servers are configured.

---

**Enjoying Omnigent?** If this is useful to you, [give us a star on GitHub ⭐](https://github.com/omnigent-ai/omnigent). Come say hi on [Discord](https://discord.gg/omnigent), or [check the latest release](https://omnigent.ai/releases).
