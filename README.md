# meeting-follow-up-email

Turns rough meeting notes or a transcript into a follow-up email with decisions, action items, owners, deadlines, and open questions—without inventing missing owners or dates.

Use it when you want to write up a meeting, send a recap, summarize next steps, or draft a follow-up after a call.

## Example

### Input (rough notes)
```text
Q4 model review call - Tues
- Me and Rohan looked at the draft 3-statement model.
- Agreed to switch the revenue build from flat % to unit-based.
- Still undecided whether to include the Phase 2 capex in the base case or upside scenario.
- Rohan to send updated unit pricing sheet by Friday.
- Me to rebuild the sensitivity tab once pricing arrives.
- Need to confirm with CFO if board deck is due Jan 12 or Jan 15.
```

### Output (follow-up email)
**Subject:** Recap & Next Steps: Q4 Model Review Call

Hi team,

Thanks for joining Tuesday's Q4 model review call. Here is a quick recap of what we aligned on and next steps.

**Decisions**
- Switch the revenue build from a flat percentage assumption to a unit-based build.

**Action items**
| Owner | Action | Due |
|---|---|---|
| Rohan | Send updated unit pricing sheet | Friday |
| I | Rebuild the sensitivity tab once pricing arrives | Not set |
| Unassigned | Confirm with CFO if board deck is due Jan 12 or Jan 15 | Not set |

**Open questions**
- Whether to include Phase 2 capex in the base case or upside scenario.

Please let me know if I missed anything or if any corrections are needed.

**Check before sending**
- Unassigned action: confirm with CFO on the board deck due date (Jan 12 vs. Jan 15).
- Missing dates: "Friday" is kept as-is (exact calendar date not known from the notes); sensitivity tab rebuild has no due date.
- Audience: written for your own team—please confirm before sending if a client or outsider will receive it.

## How to Install

### Claude Code
Save `meeting-follow-up-email/SKILL.md` to:
`~/.claude/skills/meeting-follow-up-email/SKILL.md`

Restart Claude Code if it's your first skill, then invoke with `/meeting-follow-up-email`.

### Codex
Save `meeting-follow-up-email/SKILL.md` to:
`~/.codex/skills/meeting-follow-up-email/SKILL.md`

Invoke with `$meeting-follow-up-email`.

### ChatGPT / Other Tools
Add `SKILL.md` in **Plugins → Skills**, or paste the contents of `SKILL.md` at the start of a chat with your meeting notes.
