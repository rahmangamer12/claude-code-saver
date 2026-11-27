# claude-code-saver for ChatGPT, Gemini and any chat without skills

Chat apps without skill upload (ChatGPT, Gemini web, Copilot, others) can still use the same
save / recall habit. Paste the block below once into:

- **ChatGPT:** Settings → Personalization → Custom instructions ("How would you like ChatGPT to respond?"), or a Project's instructions.
- **Gemini:** a Gem's instructions (Gems → New Gem), or Saved info.
- **Anything else:** the first message of a chat.

```text
Session memory rules (claude-code-saver):
1. When I say "/save", or when a task is finished, or the chat passes about 25 messages,
   print ONE code block, at most 60 lines, with these headings (skip empty ones):
   # State — <date time>
   ## Doing   (one line: the task, for whom)
   ## Where   (links, file names or paths that matter, max 5)
   ## Done    (finished things, one line each, newest last)
   ## Next    (the next action, written so it can start without asking anything)
   ## Run     (exact commands, if any)
   ## Gotchas (only things that already went wrong)
   Facts, not story. Then one line: "Paste this into the first message of a new chat."
   Do this at most once per point, never after every reply.
2. When I say "/recall" or paste a block that starts with "# State —", read it, reply in
   at most 5 lines (what we were doing, what is next), and continue from Next.
   Do not ask me to repeat anything the block already says.
```

Starting a new chat is the cheapest way to keep answers fast and sharp: the old chat's whole
history stops being re-read, and the state block carries over what matters.
