# discord-meeting-bot

![Three sound waves, one per person, drawn in dots](docs/banner.png)

Records a Discord call, each person on a separate track, and writes down what they
say while they talk. The transcription runs on your own computer, with
[Whisper](https://github.com/SYSTRAN/faster-whisper).

> **Unfinished.** It works, but I am still changing it. Its messages on Discord are
> in Portuguese, and so is the transcription by default.

## What it does

- Joins your voice channel and records each person separately, so the transcript
  knows who said what.
- Opens a thread and posts the transcript there as the call goes on.
- Stops by itself when everyone leaves.
- At the end, posts a `.jsonl` file ready to be summarised by Claude.

In the thread it looks like this (invented example):

```
🔴 Gravação iniciada — 12/03/2026 19:30 | Canal: Geral
🎙️ Ana: a gente fecha a lista de tarefas hoje?
🎙️ Bruno: fecha, só falta dividir quem faz o quê.
⚫ Gravação encerrada — 12/03/2026 19:30 | 2 participante(s)
```

Tell everyone in the call before you record. In many places the law requires it.

## Install

You need Python 3.11 or newer, git, and about 4 GB of free memory for the default
model.

```sh
git clone https://github.com/kenjiknk/discord-meeting-bot
cd discord-meeting-bot
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

### Create the bot on Discord

1. In the [developer portal](https://discord.com/developers/applications), choose
   **New Application**.
2. Under **Bot**, reset the token and paste it into `.env` as `DISCORD_TOKEN`.
3. Still under **Bot**, turn on **Message Content Intent**.
4. Under **OAuth2 > URL Generator**, select the scopes `bot` and
   `applications.commands`, and the permissions View Channels, Connect, Send
   Messages, Create Public Threads, Send Messages in Threads, Attach Files and Read
   Message History.
5. Open the generated URL to add the bot to your server.

## Use

```sh
python bot.py
```

The first run downloads the Whisper model. Then join a voice channel and type:

| Command | What it does |
|---|---|
| `/record` | joins your channel and starts recording |
| `/status` | shows how long it has been recording and how many people spoke |
| `/stop` | stops and posts the `.jsonl` file |
| `/leave` | stops, if recording, and leaves the channel |

New commands can take up to an hour to show up on Discord. Set `TEST_GUILD_ID` to
get them at once on your own server.

To summarise a call with [Claude Code](https://claude.com/claude-code) and `jq`:

```sh
claude -p "$(jq -r '.params.messages[0].content' meeting_YYYYMMDD_HHMMSS.jsonl)"
```

Each call is also saved in `recordings/`, as `transcript.txt` and the same `.jsonl`.

## Settings

All in `.env`. Only the token is required.

| Variable | Default | What it is |
|---|---|---|
| `DISCORD_TOKEN` | | the bot's token |
| `SUMMARY_CHANNEL_ID` | the channel of the command | where to post the transcript |
| `TEST_GUILD_ID` | | server that gets new commands at once |
| `WHISPER_MODEL` | `large-v3` | `tiny`, `base`, `small`, `medium` or `large-v3`: smaller is faster and less accurate |
| `WHISPER_LANGUAGE` | `pt` | language spoken in the call |
| `WHISPER_THREADS` | `8` | processor threads for Whisper |
| `STREAM_CHUNK_SECS` | `8` | seconds of audio in each transcribed piece |
| `SAVE_WAV` | `false` | also save one `.wav` per person |

## License

[GPL-3.0-or-later](LICENSE)
