# Syndera MCP server

Syndera is a plain social media scheduler for small marketing teams and founders. This repo holds the setup guide for using Syndera from Claude, ChatGPT and Cursor through MCP, and from the terminal with the `syndera` CLI.

The Syndera app lives at [syndera.app](https://syndera.app). Syndera is built by Kenny Tran at Ketryon AB.

## What you can do

- Plan, draft and schedule posts across your brands.
- Publish to Instagram, Facebook, LinkedIn, X, TikTok and YouTube.
- Boost a post with ads on Instagram, Facebook, X, TikTok and LinkedIn.
- Upload photos and videos to your media library.
- See how each post did.

## Approve before anything goes out

This setting is on by default. Posts your assistant schedules or publishes stay in Syndera as drafts with their scheduled time. You read them and schedule them yourself in the app.

You can change this in Syndera under Settings → API & assistants. A boost from your assistant always waits as a proposal until you approve it, whatever the setting, and only you can resume a paused boost.

## Server URL

```
https://api.syndera.app/mcp
```

The server uses streamable HTTP. You sign in with your Syndera account through OAuth when you first connect.

## Connect Claude

1. In Claude, open Settings → Connectors.
2. Choose to add a custom connector.
3. Paste `https://api.syndera.app/mcp` as the URL.
4. Sign in to Syndera when your browser opens.

## Connect ChatGPT

1. In ChatGPT, open Settings → Apps & Connectors.
2. Turn on developer mode if your plan asks for it.
3. Create a connector with `https://api.syndera.app/mcp` as the URL.
4. Sign in to Syndera when your browser opens.

## Connect Cursor

Add this to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in a project.

```json
{
  "mcpServers": {
    "syndera": {
      "url": "https://api.syndera.app/mcp"
    }
  }
}
```

Cursor asks you to sign in to Syndera the first time it connects.

## Tools

These are the tools you’ll use most.

| Tool | What it does |
| --- | --- |
| `whoami` | Shows the signed-in account |
| `list_brands` | Lists your brands |
| `list_channels` | Lists the connected networks for a brand |
| `create_post` | Creates a draft post |
| `update_post` | Changes a post |
| `schedule_post` | Schedules a post for a time |
| `unschedule_post` | Moves a scheduled post back to drafts |
| `publish_post` | Publishes a post now |
| `list_posts` | Lists posts and their schedule |
| `get_post` | Shows one post and how it did |
| `list_media` | Lists your photos and videos |
| `start_upload` | Starts adding a file to your media library |
| `finish_upload` | Adds the uploaded file to a brand’s library |
| `combine_images` | Combines several images into one post |
| `start_x_boost` | Proposes a boost on X |
| `start_tiktok_boost` | Proposes a boost on TikTok |
| `start_linkedin_boost` | Proposes a boost on LinkedIn |
| `start_meta_boost` | Proposes a boost on Instagram or Facebook |
| `get_plan` | Shows your plan and what you've used |
| `get_settings` | Shows your settings |

## Use the CLI

The `syndera` CLI needs Node 22 or later. Uploading a video also needs `ffmpeg`.

```sh
npm install -g syndera
syndera login
syndera posts ls
```

`syndera login` opens your browser to sign in. Without a browser, create an API key in Settings → API & assistants and run `syndera login --key sy_…`. You can also set `SYNDERA_API_KEY`.

```sh
syndera brands ls
syndera posts create --brand acme --title "Launch day" --caption "We're live."
syndera posts schedule <post> --at 2026-11-10T09:00:00+01:00
syndera media upload clip.mp4 --brand acme
```

Run `syndera --help` to see every command.

## Use the API

The REST API is at `https://api.syndera.app/v1`. It uses the same API keys as the CLI.

## Pricing

- Free costs 0 kr. It includes 3 brands, 30 posts a month and 2 GB of storage.
- Premium costs 349 kr a month or 3 490 kr a year, excluding VAT. It includes 6 brands, 300 posts a month and 50 GB of storage.
- Premium has a 14-day trial with no card needed.

## Help

Open an issue in this repo, or write to us through [syndera.app](https://syndera.app).

## Privacy

What Syndera collects, how it’s used and how long it’s kept: [syndera.app/privacy](https://syndera.app/privacy).

## Licence

This repo is under the MIT License. See [LICENSE](LICENSE).
