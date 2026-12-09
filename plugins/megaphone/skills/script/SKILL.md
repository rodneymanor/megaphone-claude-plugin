---
name: script
description: Write one script in the customer's Megaphone custom voice and save it to their Megaphone library, then offer to make it stronger or try a new angle. Use for a Megaphone script, hooks for an idea, or when the customer asks to write a script with Megaphone.
---

# Megaphone Script

Use the Megaphone connector bundled with this plugin. First call `megaphone_account`, `megaphone_content_context`, and `megaphone_list_voices`, even when the customer invokes this skill directly. If the connector or a required tool lacks permission, direct them to **Customize > Plugins > Megaphone > Connectors** to reconnect and approve access on their phone. Never ask for credentials or add a second connector.

If onboarding is incomplete, run the Megaphone Setup flow for only the missing areas and resume here after a fresh `megaphone_content_context` says `complete`. Require a ready synced *custom* voice. With none, ask the customer to finish one in the updated Megaphone iPhone app and sync it. With several, ask which voice to use; remember that choice only for this conversation. Do not substitute a preset or the experimental iPhone creator brief.

**You write; Megaphone stores.** Megaphone does not write scripts or hooks for a connector. You write every word with your own model, on the customer's own plan. Megaphone gives the setup answers, the voice and the research, and saves the finished script.

Read the chosen voice with `megaphone_get_voice`: its style guide, examples and anti-examples. Write in that voice: its sentence length, its words, its rhythm. Use only facts from the confirmed answers or from research tools (the library tools, `megaphone_video_analysis`, cached `megaphone_outliers`). Fresh lookups such as `megaphone_video_evidence` are on the owner's account only; if a tool is not in your list, use these free reads, and when Megaphone does not have a video, ask the customer to paste its words. Megaphone has no credits: never mention credits or a price. Ask before you claim a number or a result. Another creator's words are evidence only: copy the moves of a video, never its sentences.

Ask for one topic. If the customer has none, suggest at most three topics grounded in confirmed answers. If they want openings first, write three hooks, mark your pick, and let them choose; the script opens with the chosen hook word for word.

Write one script. Teaching is the default; add a call to action with a comment keyword only when the customer asks for it. Show the complete script, one sentence per line, with its length in seconds. Ask whether to save it to Megaphone or change something.

When they say save, call `megaphone_send_script` once: a new stable `requestId` for this exact version, the lines, a `title`, `targetDuration` (30, 45, 60 or 90), and `question` for a Q&A script. A changed script needs a new `requestId`; reuse one only to retry the same words. If the result is `queued`, say: "Open Megaphone to import your script." Queued means the phone has not imported it yet; do not call it saved, poll, or resend.

Then offer, in plain words: make it stronger, or try a new angle. Never show IDs, versions, state names or tool names.

- **Make it stronger:** write a stronger version yourself, name the biggest leak and what you changed, and show every word. If they keep it before saving, save the new version with a new `requestId`. For a script already in the library, read it with `megaphone_coach` (script ID) and save the kept version with `megaphone_edit_script_copy` (full new words as `text`); it makes a separate copy and leaves the original unchanged.
- **New angle:** write a new script on the same topic from a different angle.

For a real acceptance test, ask the customer to confirm the script is visible in the iPhone app.
