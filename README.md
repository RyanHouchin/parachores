# 🪂 Parachores

**Your AI agents do the work, then hand you the chores. Parachores hands them to Skydive.**

[![Parachores packs every chore from an AI chat onto one page, then Skydive does them](https://raw.githubusercontent.com/RyanHouchin/parachores/media/parachores.webp)](https://ryanhouchin.github.io/parachores/)

[▶ Watch it with sound (54 seconds)](https://ryanhouchin.github.io/parachores/)

Make this API key. Sign in to that thing again. Update the card before the domain expires. Every AI thread leaves a few of these behind, and they get buried in the chat or lost when it gets compacted.

Say **"wrap up"** at the end of a thread. Parachores finds every loose chore and packs them into one page. Open [Skydive](https://openai.com/index/meet-skydive/), say one sentence, and go get a coffee.

## Install

```bash
npx skills add RyanHouchin/parachores -g
```

Works with Claude Code, Codex and Antigravity. Needs Python 3.9 or newer, and nothing else. No account, no server, no API key.

## Use it

1. **End of a thread:** type `/parachores`, or say "wrap up". Add "all" (`/parachores all`) to catch every chat from the last 3 days.
2. **Read the page** that opens, and leave it open. That is what Skydive reads.
3. **Open Skydive** (Control + Space on a Mac) and say: *"Do my chores."*
4. **Say yes or no** when Skydive asks before it submits a form. Then make the last clicks that are only yours, like Buy. They're in `YOU.txt`.
5. **Back in your agent,** say "Skydive is done". Finished jobs drop off the list. Stuck ones tell you why.

## What Skydive sees

```text
J1. Make a Resend API key for the contact form
Start: https://resend.com/api-keys
Account: sam@example.com
  1. Click Create API Key
  2. Name it site-contact-form
  3. Set Permission to Sending access
  STOP HERE. Leave this window open and write READY.
Left for the human: Click Add, then save the key in your password manager

J2. Turn off GitHub emails for the site repo
Start: https://github.com/sam/site
Account: sam
  1. Click Unwatch near the top right
  2. Pick Ignore
Done when: The button shows the repo is ignored
```

Forms come with their answers, so Skydive fills in the whole thing and asks you before it clicks Submit. Your agent collects those answers from you first.

Short jobs, exact clicks. Skydive has no memory of your chats, so the page tells it everything.

## Why it doesn't forget

- **It reads the saved chat log, not the agent's memory.** When a long chat gets compacted, the agent forgets, but the log on your computer still has it.
- **Nothing gets checked off until it's saved.** If something crashes halfway, the next run reads the same messages again.
- **One list for every thread,** in Claude Code, Codex and Antigravity. Skip a day and the next run catches up.

## Who does what

| | |
|---|---|
| **Skydive** | Opens the page, fills in the whole form, flips the setting. Asks you before it submits or agrees to anything |
| **You** | The last click on anything with a password, a key, money, sending, cancelling or deleting |
| **Your agent** | Anything that never needed a screen |

You also get a three-line post-mortem per thread: what happened, what went wrong, what to do next time.

## Your files

Everything is in `~/Parachores` on your computer:

- `PARACHORES.txt`: the page. Skydive writes how it went at the bottom
- `YOU.txt`: what only you can do
- `POSTMORTEMS.md`: the three-line notes

## Before you trust it

- **Read the page before you say go.** Skydive uses your real accounts. The script blocks command line jobs and the risky last clicks it recognizes, and it ignores tool output, but no filter catches everything.
- **Keys and passwords get hidden** when they look like keys and passwords. An odd one could slip through, so don't sync `~/Parachores` anywhere public.
- **Your chat text goes to the agent you run it in.** The script itself never goes online.
- **It can't see** chores you never typed, chats in other apps, or logs that were already deleted.
- **Skydive** needs a ChatGPT plan that includes it, and it uses your weekly allowance even while it's just listening.
- **Tested on a Mac.** Windows should work, but nobody has tried it yet.

To remove it, delete the skill folder and `~/Parachores`.

Not affiliated with OpenAI or Anthropic. [MIT license](LICENSE).
