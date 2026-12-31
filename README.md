# Syndera MCP server

Syndera is a plain social media scheduler for small marketing teams and founders. This repo holds the setup guide for using Syndera from Claude, ChatGPT and Cursor through MCP, and from the terminal with the `syndera` CLI.

The Syndera app lives at [syndera.app](https://syndera.app). Syndera is built by Kenny Tran at Ketryon AB.

## What you can do

- Plan, draft and schedule posts across your brands.
- Publish to Instagram, Facebook, LinkedIn, X, TikTok and YouTube.
- Propose ad boosts on Instagram, Facebook, X, TikTok and LinkedIn, for you to approve in Syndera.
- Upload photos and videos to your media library.
- See how each post did.

Your assistant can also delete posts, files and whole brands, and sign your social accounts out. The next section says exactly what it can do.

## What your assistant can do to your account

With read and write access, your assistant can do everything in this section. With read-only access, it can only look. The sign-in page shows which one it asked for.

### Publish

- `publish_post` and `retry_post` post publicly to your connected accounts straight away.
- `schedule_post` sets a post to go out publicly at a time.
- `update_post` can change a scheduled post before it goes out. `update_media` can change the alt text, cover or slide order of a file that a scheduled post uses.
- `restore_post` brings back a deleted post. If it was scheduled and its time is still ahead, it goes out then.

**Approve before anything goes out** is on by default. While it’s on, posts your assistant schedules, publishes or retries stay as drafts until you schedule them in Syndera. A scheduled post it changes with `update_post` goes back to drafts too. Changes to a file, and a restored post you had already scheduled, don’t wait.

If you turn it off, posts go out without another question from Syndera. Only you can change this setting, in Syndera under Settings → API & assistants.

Syndera can’t take down a post that’s already live. Do that on the network.

### Delete

| Tool | What goes | Can it be undone? |
| --- | --- | --- |
| `delete_brand` | The brand, its posts and their results, its files and its channels. Channels are signed out and running boosts are stopped first | No |
| `delete_media` | A file in your library. Drafts that use it lose it. A file used by a scheduled post can’t be deleted | No |
| `delete_post` | A post in Syndera. A running boost is stopped first | Yes, for 30 days, with `restore_post`. The boost stays stopped |
| `remove_channel` | A channel, from its brand and from every post that hasn’t gone out yet | No. You can connect it again, but it doesn’t go back on those posts |
| `withdraw_boost_proposal` | A boost proposal waiting for you | No, but it can be proposed again |

These happen when the tool runs. **Approve before anything goes out** doesn’t hold them back. Posts already live stay on the networks.

### Change access to your accounts

- `disconnect_channel` signs a social account out of Syndera. The channel stays on the brand, and its scheduled posts become yours to post by hand.
- `remove_channel` signs the account out and takes the channel off the brand.
- `connect_channel_link` and `reconnect_channel_link` make a link. The account is only connected when you open the link and sign in yourself.
- The `x_boost_state`, `tiktok_boost_state`, `linkedin_boost_state` and `meta_boost_state` tools can answer with a link that asks for ads access. You allow it yourself in your browser.

Disconnecting or removing a channel stops its running boosts for good first. If a boost can’t be stopped, the channel stays, so nothing keeps spending unseen. The same goes for deleting a post or a brand.

Your assistant can’t see your passwords, make API keys, or change who can sign in to Syndera.

### Spend money

- `start_x_boost`, `start_tiktok_boost`, `start_linkedin_boost` and `start_meta_boost` make a proposal with a budget and dates. Nothing is spent until you approve it in Syndera, whatever your settings. Once you do, the network charges your own ad account.
- When a boost you approve starts, any other running boost for that brand is paused and ends. If it can’t be paused, the new one doesn’t start.
- `pause_boost` pauses a running boost and `stop_boost` ends it for good. Neither waits for approval. Only you can resume a paused boost, in Syndera.
- `checkout_link` and `billing_portal_link` make links to Stripe. You pay, change your plan or cancel there yourself.

Your assistant can’t start ad spending, pay for a plan or move money.

### Send and read

- Captions, photos and videos in a post are sent to the networks it goes to.
- `start_upload` and `finish_upload` add a file your assistant sends to Syndera. `import_media` makes Syndera fetch an image from a link you or your assistant give it.
- `request_upload` makes a link where you add files yourself.
- `get_post_comments` reads comments on your LinkedIn Page posts, with the commenters’ names, headlines and profile links.
- What your assistant reads goes to the company that provides it, under that company’s privacy policy. Our [privacy policy](https://syndera.app/privacy#assistants) lists what that can include.
- `whoami` reads your account’s email address and plan.
- Posting reminders are emailed to you. Your assistant can’t send emails or messages to anyone else.

### Stop access

In Syndera, open Settings → API & assistants and choose **Disconnect** next to your assistant. It loses access at once. The same tab lists what it changed in the last 90 days.

## Try asking

- “Draft a post about our new opening hours for LinkedIn and Facebook, and schedule it for Tuesday at 09:00.”
- “What’s scheduled for next week, and is anything missing media?”
- “How did last Tuesday’s LinkedIn post do?”
- “Prepare a 5-day boost for our latest Instagram post, so I can approve it in Syndera.”

## Server URL

```
https://api.syndera.app/mcp
```

The server uses streamable HTTP. You sign in with your Syndera account through OAuth when you first connect.

## Connect Claude

This repo is also a Claude plugin. It holds the server’s address and nothing else: no code, hooks or commands that run on your computer. You can also add the server yourself:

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

This is every tool on the server. Tools that change, delete or publish something, or propose ad spending, are marked as such for your assistant, so it can ask you first.

### Look things up

| Tool | What it does |
| --- | --- |
| `whoami` | Shows the signed-in account and its plan |
| `list_activity` | Lists what assistants, the CLI and API keys changed in the last 90 days |
| `list_brands` | Lists your brands |
| `get_brand` | Shows one brand |
| `list_channels` | Lists the social accounts on your brands |
| `get_tiktok_creator` | Shows what a TikTok account allows, such as who can watch |
| `list_posts` | Lists posts, their schedule and how they did |
| `get_post` | Shows one post and how it did |
| `get_post_comments` | Reads the comments on a LinkedIn Page post |
| `list_media` | Lists your photos and videos |
| `get_upload_request` | Shows the files you added through an upload link |
| `media_storage` | Shows how much storage you’ve used |
| `get_plan` | Shows your plan and what it includes |
| `get_settings` | Shows your settings |

### Posts

| Tool | What it does |
| --- | --- |
| `create_post` | Creates a draft post |
| `update_post` | Changes a post, including a scheduled one |
| `schedule_post` | Schedules a post to go out publicly at a time |
| `unschedule_post` | Moves a scheduled post back to drafts |
| `publish_post` | Publishes a post now |
| `retry_post` | Publishes a failed post again, where it hasn’t gone out |
| `delete_post` | Deletes a post from Syndera |
| `restore_post` | Puts back a post deleted in the last 30 days |
| `mark_posted` | Records a post you put up by hand as published |
| `mark_network_posted` | Records one network of a post as put up by hand |

### Brands and channels

| Tool | What it does |
| --- | --- |
| `create_brand` | Adds a brand |
| `update_brand` | Changes a brand’s details |
| `delete_brand` | Deletes a brand and everything in it for good |
| `connect_channel_link` | Makes a link for you to connect a social account |
| `reconnect_channel_link` | Makes a link for you to sign a channel in again |
| `disconnect_channel` | Signs a social account out of Syndera |
| `remove_channel` | Signs a social account out and takes it off its brand |

### Media

| Tool | What it does |
| --- | --- |
| `start_upload` | Starts adding a file to your media library |
| `finish_upload` | Adds the uploaded file to a brand’s library |
| `import_media` | Adds an image from a link or a chat attachment |
| `request_upload` | Makes a link for you to add files yourself |
| `combine_images` | Combines 2 to 20 images into one carousel |
| `update_media` | Changes a file’s name, alt text, cover or slide order |
| `delete_media` | Deletes a file for good |

### Boosts

| Tool | What it does |
| --- | --- |
| `x_boost_state`, `tiktok_boost_state`, `linkedin_boost_state`, `meta_boost_state` | Show whether Syndera may run ads for a post, and on which ad accounts |
| `x_targeting`, `linkedin_targeting` | Look up places, interests, industries and other targeting options |
| `x_estimate` | Shows how many people X says a boost could reach |
| `start_x_boost` | Proposes a boost on X |
| `start_tiktok_boost` | Proposes a boost on TikTok |
| `start_linkedin_boost` | Proposes a boost on LinkedIn |
| `start_meta_boost` | Proposes a boost on Instagram or Facebook |
| `withdraw_boost_proposal` | Takes back a proposal that’s waiting for you |
| `pause_boost` | Pauses a running boost |
| `stop_boost` | Ends a boost for good |
| `x_boost_stats`, `tiktok_boost_stats`, `linkedin_boost_stats`, `meta_boost_stats` | Show a boost’s results |

### Plan and settings

| Tool | What it does |
| --- | --- |
| `checkout_link` | Makes a Stripe link where you can pay for Premium |
| `billing_portal_link` | Makes a Stripe link where you manage your plan, card and invoices |
| `update_settings` | Changes theme, motion, keyboard shortcuts, email alerts, posting reminders or time zone |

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

The CLI and API keys can delete, publish and sign accounts out too. They follow **Approve before anything goes out** for posts and boosts. If you turn it off, a boost started from the CLI or with an API key starts spending without waiting for you, and they can resume a paused one.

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
