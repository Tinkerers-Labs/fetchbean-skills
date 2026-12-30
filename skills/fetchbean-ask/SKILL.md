---
name: "fetchbean-ask"
description: "Ask the user a question while they are away from the chat, and wait for the answer, through fetchbean. The question reaches their fetchbean dashboard, the fetchbean iPhone app if they use it, and Telegram if they linked it. Use when a background, scheduled or long-running agent needs a decision, an approval or a missing fact from its user, or when the user says 'ask me on my phone', 'ping me if you need me', 'I'm heading out, message me', 'get my approval first', 'check with me before you deploy', or 'don't stop, just ask me'. Works from Claude Code, Codex, Cursor or any agent with a shell or the fetchbean MCP server, on a fetchbean key alone. Not for a user who is replying in this chat (ask there), for news that needs no answer, or for messaging anyone else."
---

# Ask the user (via fetchbean)

Ask, wait for free, then act on exactly what came back. Only the signed-in person can answer. An API key cannot, so an agent can never approve its own request.

## Before you ask

- **If they are replying in this chat,** ask here instead.
- **If you can find it out,** look it up.
- **If it can be undone and is yours to decide,** decide, and say what you chose in your result.
- **If you have several questions,** ask only the ones that block you, and keep working on everything else.

## Setup (once)

There is no service to connect. Save a fetchbean key from https://fetchbean.com/app:

```bash
mkdir -p ~/.config/fetchbean
printf '%s' 'fb_...' > ~/.config/fetchbean/key
chmod 600 ~/.config/fetchbean/key
curl -fsS https://fetchbean.com/wait.sh -o ~/.config/fetchbean/wait.sh
```

If the key has limited permissions, it needs write access to questions. To get alerts on a phone, the user signs in to the fetchbean iPhone app with the same account and turns on alerts, or links Telegram in the dashboard. Without either, questions only wait in the dashboard. They choose which questions ring, and quiet hours can hold back even urgent ones, so never count on an instant answer.

## 1. Ask

```bash
curl -sS https://api.fetchbean.com/v1/run \
  -H "X-API-Key: ${FETCHBEAN_API_KEY:-$(cat ~/.config/fetchbean/key)}" \
  -H "Content-Type: application/json" \
  -d '{"provider":"fetchbean","endpoint":"/human/ask","input":{
        "question":"Version 2.4 is ready. Publish it to everyone, or start with 10%?",
        "context":"All checks passed. The last release had one crash report in its first hour.",
        "options":["Start with 10%","Publish to everyone","Do not publish"],
        "recommended":"Start with 10%",
        "expires_in_minutes":480,
        "asked_by":"release agent, my-app",
        "key":"my-app:release-2.4"}}'
```

Keep the `id` from the result. Over MCP, call `run` with the same `provider`, `endpoint` and `input`.

| Field | How to use it |
|---|---|
| `question` | Up to 1,000 characters. A phone alert shows only the first 180, so put the decision there |
| `context` | What they need to know to decide without opening a laptop |
| `attachments` | Up to 6 screenshots, clips or links, as `{"url", "title", "type"}`. See below |
| `options` | 2 to 4 short answers (100 characters each at most). They can always write their own. Leave it out only when you need a fact |
| `recommended` | Your suggestion. It is shown and never followed by itself |
| `default` | The answer that counts if they do not reply in time. **Only for choices that can be undone.** Leave it out for spending, publishing, deleting, or messaging people |
| `expires_in_minutes` | Up to 30 days. Left out, it is 1 hour with a `default` and 1 day without. Allow for sleep |
| `urgent` | Set to `true` to make their iPhone ring like an alarm until they answer. Only when waiting an hour would cause harm or real cost, such as a live outage or money being spent. Used for less, they will turn it off |
| `asked_by` | Your name and project. It is the title of the alert |
| `key` | Your own name for this question, such as `my-app:release-2.4`. Asking again with it returns the first question, so a restart does not ask twice |

Never put passwords, keys or private customer data in a question. Its text appears on a lock screen.

### Show them what you mean

Attach a picture or clip when the decision is about how something looks or behaves. Any `https` address works: a pull request, a preview, an image. `title` says what it shows, such as `before`. Set `type` to `image` or `video` only when the address does not end in an extension like `.png` or `.mp4`.

For a file on this machine, publish it first (png, jpg, webp, gif, mp4 or mov, up to 25 MB), then attach the `url` from the result:

```bash
curl -sS https://api.fetchbean.com/v1/artifacts/files \
  -H "X-API-Key: ${FETCHBEAN_API_KEY:-$(cat ~/.config/fetchbean/key)}" \
  -F "file=@./screenshot.png" -F "title=New checkout page" \
  -F "visibility=private" -F "ttl=7d"
```

```json
"attachments": [{"url": "https://fetchbean.com/a/art_...", "title": "New checkout page"}]
```

`private` means only the account owner can open it. `ttl` is `1h`, `24h`, `7d` or `never`: pick one longer than the question stays open. Check the picture for keys and customer data before you send it.

## 2. Wait

The wait script is free. It prints the result as JSON and exits:

```bash
sh ~/.config/fetchbean/wait.sh question qst_...
```

- **Claude Code:** run it in the background and carry on with other work. You are told when it exits.
- **Codex:** run it and let it finish.
- **Exit 3** means no answer yet, so run it again. It gives up after 25 minutes; change that with `-m <minutes>`. Use `-m 9` in `claude -p`, which ends background commands after 10 minutes.
- **If your session will close,** give it a command to resume you. The result arrives on its standard input. It does not survive a reboot.

```bash
nohup sh ~/.config/fetchbean/wait.sh -m 0 question qst_... -- claude -p "The question ended. Continue." --resume <session-id> >wait.log 2>&1 &
nohup sh ~/.config/fetchbean/wait.sh -m 0 question qst_... -- codex exec resume <session-id> "The question ended. Continue." >wait.log 2>&1 &
```

Without the script, `GET https://api.fetchbean.com/v1/wait?question=<id>&seconds=300` with the same key does the same. `done` is false when time ran out first, so call it again. Over MCP, `run` `/human/answer` with `{"id":"qst_...","wait_seconds":30}` also works, at 1 credit a call.

## 3. Act on the answer

Read `question` in the result:

| What came back | What to do |
|---|---|
| `status: answered` | Do what `answer` says, and read `note` if there is one |
| `own_words: true` | They wrote something instead of picking an option. Read it, and do not take it as a yes |
| `answered_via: default` | Nobody replied and your `default` was used. That is not approval |
| `status: expired` | No answer. Do not go ahead. Finish what does not depend on it and say what is waiting |
| `status: cancelled` | It was dismissed or withdrawn. Do not go ahead, and do not ask the same thing again |

If the question stops mattering, withdraw it so they are not asked for nothing: `run` `/human/cancel` with `{"id":"qst_...","reason":"the build was replaced"}`. `/human/questions` lists recent questions and their answers.

## Cost

Asking costs 10 credits ($0.001), and so does publishing a file. Withdrawing costs 1. Waiting with the script is free.

Check the current fields any time with `GET https://api.fetchbean.com/discover?q=ask a human` (no key needed).
