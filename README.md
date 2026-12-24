# ACE Music API examples: ACE Music v1 and free ACE-Step v1.5 XL songs, covers and stems (useapi.net)

Node.js and Python examples for the [ACE Music API](https://useapi.net/docs/api-acemusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api). Each request makes two songs, from a short idea or from your own lyrics, and you can then cover, remix, edit or mash up those songs, or split them into stems. It runs on your [ACE Music subscription](https://acemusic.ai/pricing/): Free, Creator $9.90 or Artist $29 a month (as of November 2026). ACE-Step v1.5 XL songs use no credits on any ACE Music plan. useapi.net is a third-party service, not affiliated with ACE Music or Timedomain.

[![A drum and bass song made with the ACE Music API from one photo: a dancer in a furry turquoise robot costume, with the sound wave of the song below](https://i.ytimg.com/vi/z_aOmILvIng/maxresdefault.jpg)](https://youtube.com/shorts/z_aOmILvIng)

*One photo and one prompt in, a full drum and bass song out, on ACE Music v1. [Hear it on YouTube](https://youtube.com/shorts/z_aOmILvIng), or [see the request](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#guide-songs-with-your-own-audio-and-images).*

ACE Music v1 ranks #2 on [Artificial Analysis' vocal music leaderboard](https://artificialanalysis.ai/music/leaderboard/vocals), ahead of Suno v6 (as of December 2026).

## New in December 2026

- **December 23:** [your accounts](https://useapi.net/docs/api-acemusic-v1/get-acemusic-accounts?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) show their ACE Music plan in `plan`, `plan_name` and `plan_original`.
- **December 16:** [sign in with Google](https://useapi.net/docs/start-here/setup-acemusic?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) in the automated setup. When ACE Music ends the session, we try to sign in again for you.
- **December 15:** the [automated setup](https://useapi.net/docs/start-here/setup-acemusic?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) adds your account in a remote browser, so you copy no cookies.

## Models and features

| Model or feature | What it does | Docs |
|---|---|---|
| **ACE Music v1** (`acemusic-v1`) | The default model. Full songs of 30 seconds to 10 minutes from an idea, or from your own style and lyrics | [POST /music](https://useapi.net/docs/api-acemusic-v1/post-acemusic-music?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |
| **ACE Music v1.1 Preview** (`acemusic-v1.1`) | Writes a score first, then the audio, so it can also make covers and mashups | [POST /music](https://useapi.net/docs/api-acemusic-v1/post-acemusic-music?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |
| **ACE-Step v1.5 XL** (`ace-step-1.5-xl`) | The open-source model, free on every plan. Songs of 10 seconds to 4 minutes at the tempo, key and time signature you set | [POST /music](https://useapi.net/docs/api-acemusic-v1/post-acemusic-music?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |
| **Cover, remix, edit** | The song in a new style, a remix, or one part made again with new words. Remix and edit run on ACE-Step, for no credits | [POST /music](https://useapi.net/docs/api-acemusic-v1/post-acemusic-music?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |
| **Mashup** | Two or three songs into one | [POST /music](https://useapi.net/docs/api-acemusic-v1/post-acemusic-music?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |
| **Your own audio or a picture** | Upload a song or an image to guide a new song | [POST /files](https://useapi.net/docs/api-acemusic-v1/post-acemusic-files?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |
| **Stems** | Vocals and instrumental, or drums, bass, guitar, keys, strings, synth and more. Creator or Artist | [POST /music/stems](https://useapi.net/docs/api-acemusic-v1/post-acemusic-music-stems?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |
| **MP3, WAV, MIDI and MusicXML** | Downloads of a song. WAV, MIDI and MusicXML need Creator or Artist | [GET /music/download](https://useapi.net/docs/api-acemusic-v1/get-acemusic-music-download?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |
| **Score** | The sheet music of a song as text | [GET /music/score](https://useapi.net/docs/api-acemusic-v1/get-acemusic-music-score?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |
| **Lyrics and style writers** | ACE Music writes the lyrics or the style, for no credits | [POST /music/lyrics](https://useapi.net/docs/api-acemusic-v1/post-acemusic-music-lyrics?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api), [POST /music/style](https://useapi.net/docs/api-acemusic-v1/post-acemusic-music-style?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) |

## Examples

Every example has a Node.js script (`.mjs`) and a Python twin (`.py`) with no dependencies, and most read their requests from a `prompts.json` you edit. They wait for the jobs and download the songs into `output/`. The full walkthrough: **[How to Generate AI Songs with the ACE Music API](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api)**.

| Example | What it does | Tutorial section |
|---|---|---|
| [`songs-from-prompt/`](./songs-from-prompt) | Songs from a description on **ACE Music v1**, **v1.1 Preview** and **ACE-Step v1.5 XL**: ACE Music writes the style, lyrics and title | [Make songs from a prompt](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#make-songs-from-a-prompt) |
| [`custom-lyrics/`](./custom-lyrics) | Your own lyrics, style and title, an instrumental, Spanish lyrics, and lyrics and a style written by ACE Music's writers | [Sing your own lyrics](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#sing-your-own-lyrics) |
| [`ace-step-options/`](./ace-step-options) | **ACE-Step** at an exact tempo, key, time signature and length, for no credits | [Tempo, key and time signature](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#control-tempo-key-and-time-signature-with-ace-step) |
| [`covers-remix-edit/`](./covers-remix-edit) | Cover a song in a new style, remix it, or rewrite seconds 30 to 50 with new words | [Covers, remixes and edits](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#covers-remixes-and-edits) |
| [`mashup/`](./mashup) | Two or three songs into one on **ACE Music v1.1**, with `model` and `modelUsed` | [Mashups](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#mash-up-two-or-three-songs) |
| [`upload-reference/`](./upload-reference) | Upload your own audio or a picture and make songs guided by it | [Your own audio and images](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#guide-songs-with-your-own-audio-and-images) |
| [`stems-and-downloads/`](./stems-and-downloads) | Vocal and instrumental or every stem, MP3, WAV, MIDI, MusicXML and the score in ABC notation | [Stems](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#split-a-song-into-stems), [downloads](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#download-mp3-wav-midi-and-musicxml) |
| [`async-webhooks/`](./async-webhooks) | Sync and async requests, job polling, `replyUrl` webhooks and a small webhook receiver | [Sync, async and webhooks](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#sync-async-and-webhooks) |
| [`library/`](./library) | List an account's songs, read one with fresh links, delete one | [Your Library](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#your-library) |
| [`accounts/`](./accounts) | Add an ACE Music account, read its live credits, set `maxJobs` | [Several accounts](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#several-ace-music-accounts) |

## Quick start

You need [Node.js](https://nodejs.org) 21 or newer or [Python](https://www.python.org) 3.8 or newer, a useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api), and an ACE Music account added with [Setup ACE Music](https://useapi.net/docs/start-here/setup-acemusic?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) (one [$15/month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) covers every useapi.net API and 3 ACE Music accounts):

```bash
git clone https://github.com/useapi/acemusic-api.git
cd acemusic-api
export USEAPI_TOKEN=user:12345-...        # your useapi.net API token
export ACEMUSIC_EMAIL=you@example.com     # optional: the ACE Music account to use
node songs-from-prompt/songs-from-prompt.mjs --only 3
# or, the same with Python:
python3 songs-from-prompt/songs-from-prompt.py --only 3
```

`--only 3` runs the third prompt, an ACE-Step song that uses no credits, so you can try it on a Free account. Then chain the examples: every job record a script saves in its `output/` folder holds the songs' `songId`s, and `--from <job>.json --pick 1` hands song 1 to the next script.

```bash
# your own lyrics on ACE Music v1 (4 credits)
node custom-lyrics/custom-lyrics.mjs --only 1
# cover it (4 credits), remix it and rewrite seconds 30 to 50 (no credits)
node covers-remix-edit/covers-remix-edit.mjs --from custom-lyrics/output/<job>.json --pick 1
# split it into vocal + instrumental (5 credits) and download WAV, MIDI, MusicXML and the score (paid ACE Music plans)
python3 stems-and-downloads/stems-and-downloads.py --from custom-lyrics/output/<job>.json --pick 1 --score
```

The scripts that start something new take `--email` to pick an account (a song, an upload or a job already names the account it is on), and the ones that read `prompts.json` take `--prompts` and `--only 1,3`. The shared helpers are in [`lib/`](./lib): one API call with retries on `429` and `503`, job polling, downloads and a spend ledger (`output/ledger.jsonl`).

## What it costs

ACE Music charges its own credits per request, from the plan you already pay for (as of November 2026):

| Request | Credits |
|---|---|
| Two songs on ACE Music v1 or v1.1 | 4 |
| Two songs on ACE-Step v1.5 XL | 0, on every plan |
| Stems: vocal + instrumental / every stem | 5 / 60, paid plans |
| Score of an ACE-Step song, first read | 1 |
| Lyrics and style writers, uploads, WAV, MIDI and MusicXML | 0 in our tests (WAV, MIDI and MusicXML need a paid plan) |

A song costs 2 credits, from $0.013 on Artist billed yearly to $0.023 on Artist monthly. The [API overview](https://useapi.net/docs/api-acemusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#pricing) has the price on every plan. Making every song for our tutorial with these scripts used 117 credits on an Artist account, 65 of them for the two stem splits.

## MCP server

[![ACE Music MCP connector](https://glama.ai/mcp/connectors/net.useapi/acemusic/badges/score.svg)](https://glama.ai/mcp/connectors/net.useapi/acemusic)

useapi.net also runs a hosted [Model Context Protocol](https://modelcontextprotocol.io) server for ACE Music, so an AI assistant such as the Claude app, ChatGPT, Claude Code, Cursor or VS Code Copilot can make songs on your ACE Music account. It has 15 tools: songs from an idea or your own lyrics, covers, remixes, edits, mashups, stems, scores, downloads, the lyrics and style writers, uploads, jobs and accounts. Nothing to install or run locally.

- Endpoint: `https://api.useapi.net/v1/acemusic/mcp`
- Transport: Streamable HTTP
- Authorization: your useapi.net API token in the `Authorization: Bearer …` header. The Claude app and ChatGPT sign in with OAuth instead.

Claude Code:

```bash
claude mcp add --transport http useapi-acemusic https://api.useapi.net/v1/acemusic/mcp --header "Authorization: Bearer YOUR_API_TOKEN"
```

Cursor, VS Code, the Claude app, ChatGPT and the full tool list: [ACE Music MCP server docs](https://useapi.net/docs/api-acemusic-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api).

## Use with Claude Code

This repo is also a Claude Code plugin marketplace. The plugin adds the hosted ACE Music MCP server, and reads your token from the `USEAPI_TOKEN` environment variable, so set it before you start Claude Code:

```bash
export USEAPI_TOKEN=user:12345-...      # your useapi.net API token
```

Then, inside Claude Code:

```
/plugin marketplace add useapi/acemusic-api
/plugin install acemusic@useapi-acemusic
```

On Claude Code 2.1.275 or later, `/plugin install acemusic --marketplace useapi/acemusic-api` does both in one step. Run `/mcp` to check that `useapi-acemusic` is connected.

## Use with Gemini CLI

This repo is also a Gemini CLI extension with the same MCP server:

```bash
gemini extensions install https://github.com/useapi/acemusic-api
```

The install asks for your useapi.net API token and keeps it in the system keychain. Change it later with `gemini extensions config useapi-acemusic`, and check the connection with `gemini mcp list`.

## Common questions

<!-- Facts from the useapi.net ACE Music API overview and the ACE Music tutorial, read 2026-12-23. acemusic.ai/pricing: Creator $9.90, Artist $29 a month (as of November 2026). -->

### Is there an ACE Music API?

Yes, through useapi.net: the [ACE Music API](https://useapi.net/docs/api-acemusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) runs ACE Music v1, ACE Music v1.1 Preview and ACE-Step v1.5 XL over REST on your own ACE Music account, the Free plan included. These examples call every part of it.

### Is there a free ACE-Step API?

Through useapi.net, ACE-Step v1.5 XL songs use no credits on any ACE Music plan, the Free plan included. You need no GPU and no installation, only a useapi.net subscription at $15 a month, which covers every API. The [`ace-step-options/`](./ace-step-options) example sets the tempo, the key, the time signature and the length.

### How much does the ACE Music API cost?

Through useapi.net, an ACE Music v1 song uses 2 credits of your ACE Music plan, which is about $0.020 on Creator, and an ACE-Step v1.5 XL song uses none. The [price table](https://useapi.net/docs/api-acemusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#pricing) shows every plan.

### Can Claude or ChatGPT make songs with ACE Music?

Yes, through the useapi.net [ACE Music MCP server](https://useapi.net/docs/api-acemusic-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api), with 15 tools and nothing to install. It does more than ACE Music's own server at `acemusic.ai/mcp`: it adds the free ACE-Step v1.5 XL model, MP3 downloads on the Free plan, stems, one-call covers, remixes, edits and mashups, MusicXML, and several accounts behind one token. See the [full comparison](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#useapinet-vs-ace-musics-own-mcp-server).

### Is ACE Music a Suno API alternative?

Yes, and through useapi.net you can call it today: ACE Music writes and sings full songs from one idea or from your lyrics, and it also makes covers, mashups and stems. See the [Suno API alternative](https://useapi.net/docs/articles/suno-api-alternative?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) comparison.

More answers: [How to Generate AI Songs with the ACE Music API](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api#questions).

## Tutorials and videos

- [How to Generate AI Songs with the ACE Music API](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api). Also in [中文](https://useapi.net/docs/articles/ace-music-api-tutorial-zh?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [日本語](https://useapi.net/docs/articles/ace-music-api-tutorial-ja?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Español](https://useapi.net/docs/articles/ace-music-api-tutorial-es?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Português](https://useapi.net/docs/articles/ace-music-api-tutorial-pt?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Tiếng Việt](https://useapi.net/docs/articles/ace-music-api-tutorial-vi?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Bahasa Indonesia](https://useapi.net/docs/articles/ace-music-api-tutorial-id?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [ไทย](https://useapi.net/docs/articles/ace-music-api-tutorial-th?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api)
- [Suno API Alternative: ACE Music, Mureka, Lyria 3.5, TemPolor and MiniMax](https://useapi.net/docs/articles/suno-api-alternative?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api). Also in [中文](https://useapi.net/docs/articles/suno-api-alternative-zh?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [日本語](https://useapi.net/docs/articles/suno-api-alternative-ja?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Español](https://useapi.net/docs/articles/suno-api-alternative-es?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Português](https://useapi.net/docs/articles/suno-api-alternative-pt?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Tiếng Việt](https://useapi.net/docs/articles/suno-api-alternative-vi?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Bahasa Indonesia](https://useapi.net/docs/articles/suno-api-alternative-id?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [ไทย](https://useapi.net/docs/articles/suno-api-alternative-th?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api)
- [Five AI Music APIs on the Same Six Briefs: ACE Music v1, TemPolor v4.8, MiniMax Music-3.0, Lyria 3.5 and Mureka V9.5](https://useapi.net/docs/articles/ai-music-flagships-compared?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api), with the [video](https://www.youtube.com/watch?v=MSUGckk4JqU). Also in [中文](https://useapi.net/docs/articles/ai-music-flagships-compared-zh?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [日本語](https://useapi.net/docs/articles/ai-music-flagships-compared-ja?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Español](https://useapi.net/docs/articles/ai-music-flagships-compared-es?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Português](https://useapi.net/docs/articles/ai-music-flagships-compared-pt?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Tiếng Việt](https://useapi.net/docs/articles/ai-music-flagships-compared-vi?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [Bahasa Indonesia](https://useapi.net/docs/articles/ai-music-flagships-compared-id?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) · [ไทย](https://useapi.net/docs/articles/ai-music-flagships-compared-th?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api)
- Video: [Bleep Boop Bounce, a drum and bass song from one photo](https://youtube.com/shorts/z_aOmILvIng)

More music APIs with examples: [mureka-api](https://github.com/useapi/mureka-api), [flowmusic-api](https://github.com/useapi/flowmusic-api) (Google's Lyria 4), [tempolor-api](https://github.com/useapi/tempolor-api) and [ai-music-comparison](https://github.com/useapi/ai-music-comparison).

## About useapi.net

[useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) is a third-party REST API for AI websites, not affiliated with ACE Music or Timedomain. The ACE Music API runs on your [ACE Music subscription](https://acemusic.ai/pricing/), so you make songs at its plan credit prices. See the [model matrix](https://useapi.net/model-matrix?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api) and pricing on the [API overview](https://useapi.net/docs/api-acemusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api).

Is ACE Music working right now? See the [status page](https://useapi.net/status?api=acemusic&utm_source=github.com&utm_medium=referral&utm_campaign=acemusic-api).

Visit our [Discord Server](https://discord.gg/w28uK3cnmF) or [Telegram Channel](https://t.me/use_api) for any support questions and concerns.

We regularly post guides and tutorials on the [YouTube Channel](https://www.youtube.com/@useapi-net).

## License

The example code in this repository is released under the [MIT License](./LICENSE). It covers the example scripts only, not the useapi.net service or API.
