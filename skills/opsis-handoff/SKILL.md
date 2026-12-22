---
name: opsis-handoff
description: Put the outcome of a chat into Opsis when the user asks for it or agrees to it. Use when the user says to save, remember or add something to Opsis, asks for a follow-up to be set up, or says a task in Opsis is done.
---

# Putting work into Opsis

Opsis helps the user across all their apps. A plan or decision saved here is there when they next write about it, and a task added here is prepared for them to review and send.

## Only when the user wants it

Call these tools when the user asks, or says yes after you offer. When a chat ends in a decision, a plan or a follow-up they will act on elsewhere, you may offer once, in one line. Do not save anything they did not ask for or agree to.

## Which tool

- **Something that needs doing** (a reply, a meeting to arrange, a follow-up): `add_task`. Say who it is for, any date, and any wording already agreed. Opsis drafts it. It is not sent until the user sends it in the Opsis app, so never say it was.
- **Something to keep** (a plan, a decision and its reason, a note, a draft): `save_to_opsis`.
- **A lasting fact about the user** they asked Opsis to remember (their role, someone they work with, how they like things written): `remember`. Only what they said or gave in this conversation. If it corrects something Opsis has, get its id from `list_memory` and pass it as `replaces`.
- **A task the user says is done**: `list_tasks` to find it, then `complete_task` with its id. If more than one could be meant, ask.

## Writing a note

- `title`: a few words, the way the user would name it ("Acme renewal pricing", "Fix checkout race").
- `kind`: plan, decision, note, task or draft.
- `text`: complete on its own, a few short lines. Lead with the outcome. Keep the names, figures, dates and links that matter.
- `people`, `due`, `project`: when they apply.
- Never include passwords, keys, tokens or other secrets, or anything private about other people.

## Afterwards

Say in one line what you saved or added, by its title. If the user wants a note gone, call `delete_saved` with the id it returned.
