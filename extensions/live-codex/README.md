# pi-live-codex

Talk to OpenAI Codex from Pi.

```sh
pi install npm:pi-live-codex
```

Requires Node 22.19+ and a microphone.

```text
/login openai-codex
/live            start voice mode
/live <voice>    start with a voice
/live-transcript [status|on|off]  save spoken turns in Pi chat
/live-memory [preview|on|off|note|forget]  share recent chat with voice
/live-relay      share this machine's audio over SSH (start, stop, status)
```

| Key | Action |
| --- | --- |
| `Ctrl+L` | Toggle live mode if not reserved by Pi (otherwise use `/live`) |
| `Esc` | End voice mode |
| `Space` (empty editor) | Mute or resume |
| Type or paste, then `Enter` | Share text with voice without starting work |

Shared text appears in the live transcript and reaches voice immediately as silent reference context. Then describe what you want aloud; the next backend request includes the text. Enter alone does not request analysis or approve an action.

Drop image files into the session to attach them to the next backend request. Voice receives the filenames, not the image contents; it can discuss the images after the backend returns its findings. Dropping images does not start work. Clipboard image paste is not supported by the live editor.

The voice model answers conversation directly, sends corrections to the current voice task (“use staging instead”), and queues independent requests in order (“also review the docs”). A correction reaches Pi after the current tool batch or just before the task finishes. It cannot interrupt a command or redirect a background worker. A stale correction does not start a new task. Shared text and images stay attached to the next new request, not a correction. You can still ask for status, cancel work, and answer confirmations.

The footer counts different things:

- **Unsaved turns** are finalized utterances from either speaker waiting to enter Pi chat when transcript saving is on. They never start work.
- **Tasks running** counts requests in progress, including those with background work still running. Multiple workers on one request count once.
- **Requests queued** are new tasks waiting for Pi to be idle and the previous foreground request to finish. Background work alone doesn't block the next request.

One spoken request can count as both a turn and a task. Pi logs queued request text as extension data even with transcript saving off. That log isn't a restartable queue. Esc discards requests and corrections not yet handed to Pi, but doesn't cancel dispatched work or discard buffered transcript turns.

Only one Pi session owns the microphone at a time. Starting voice in another session asks to move it, then pauses the first; it keeps its transcript and drafts, and its work keeps running. Resuming restores the conversation and any results that arrived while paused, and voice stays quiet until you speak.

## Continuing a conversation across voice and text

On the first `/live`, choose **Both** for two-way continuity, either direction alone, or neither. Esc cancels before connecting. You can also set each direction outside a call. Choices last until reload, session replacement or tree navigation.

- **Voice → Pi** (`/live-transcript on`): each nonblank finalized utterance from you and the assistant becomes an ordinary Pi user or assistant turn. After Esc, type a follow-up or resume the session later. This saves the full transcript text, not audio, partial captions, typed reference notes or a summary. The editor's `--live-transcript-limit` doesn't truncate chat history. Normal Pi compaction still applies; `--no-session` is temporary.
- **Pi → voice** (`/live-memory on`): each connection shares excerpts from this branch, including saved speech, summaries and any pin. `/live-memory preview` shows a snapshot. The 12,000-character seed includes up to 24 chat messages and 40 spoken turns; pending work updates can also use that budget. Unsaved spoken turns and pins live only in memory. `/live-memory forget` clears that cache and pin, not Pi history.

**Privacy:** Saved speech is verbatim, including sensitive text. It has the same visibility as typed chat to models, extensions, exports and shares. `/live-transcript off` stops saving future calls; `/live-memory off` stops sharing prior context with voice. Neither erases chat or changes normal task delegation.

Recording a turn doesn't submit a prompt, run slash commands or repeat work. During a coding run, speech waits in memory until the next typed prompt is delivered or the run settles, even if you press Esc. Let it finish saving before quitting. End voice before switching branches. Unfinished captions and still-buffered speech can be lost on a crash.

Native transcript support uses a compatibility adapter for Pi 1.10–1.12, not a public extension API. On opt-in it briefly wraps `AgentSession.getContextUsage` during a single synchronous call to identify the session, then restores it. It uses Pi's session manager, context refresh and internal UI events, without patching Pi files. If unavailable, use `/live-transcript off` to continue without saving.

## Over SSH

Voice uses the microphone and speaker of the machine Pi runs on. To talk to a remote Pi (plain SSH or Herdr) through your local machine, run a relay locally and forward its socket:

```text
/live-relay            in a local Pi; keep it open
```

```sh
ssh -N -R /home/you/.pi/live-codex-relay.sock:$HOME/.pi/live-codex-relay.sock remote
```

Then `/live` on the remote. Audio flows directly between your machine and OpenAI; only control messages cross SSH. Any Pi that can reach `~/.pi/live-codex-relay.sock` uses the relay, including local ones. Starting voice while another session uses the relay offers to move it, as on one machine. The relay's footer status shows `⇄ relay` while idle and `⇄ <host>` while a session uses it.

The remote `~/.pi` directory must exist. Set `StreamLocalBindUnlink yes` in the remote `sshd_config`, or remove the stale socket, before reconnecting. Use a dedicated forward: Herdr's own SSH connection closes when idle.
