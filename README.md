# Video Action Draft Reviewer

Review temporal action annotations against local video. Open the single HTML file in a desktop browser to inspect evidence, refine intervals, consolidate labels, and export a reviewed draft or a training dataset. Video and annotations stay on your computer. The workbench needs no installation, server, or internet connection.

## Quick start

1. Open [action_reviewer.html](action_reviewer.html).
2. Choose **Try Live Demo** to review a 16-second animated electronic assembly. To try importing a file, select **Open draft** and choose [example_machine_draft.json](example_machine_draft.json) to explore seven assembly actions, two deferred observations, and an unscanned window. The sample works without video.
3. For your own footage, drop a local video and its annotation file onto the page. Click an interval, turn on **Loop selected**, and adjust the boundaries while watching the evidence.
4. Choose **Approve** or **Reject** to advance to the next pending action. Download **Export Reviewed Draft** to keep a portable copy of the review.

## Review tools (v1.2)

- Zoom the timeline up to 16x, scrub its ruler, or drag either edge of the selected interval. Undo reverses an entire trim gesture.
- Use the command palette to find an action by either language’s label, atomic action, object, tool, description, ID, or timestamp. The sun/moon button switches between Cinema Dark and Daylight Studio.
- Colored intervals distinguish approved, rejected, observed, and uncertain actions. Hatched windows show failed scans.
- Search the queue or filter by decision, confidence, and pending English synchronization. Inspect evidence timestamps, warnings, and merge notes.
- Edit the action label, atomic `action` verb, target `object`, and operating `tool` (empty means JSON `null` for bare-hand work). Autocomplete uses the catalog and current actions.
- Review embedded bilingual drafts with the **中文 / EN** switch. Chinese fields are displayed by default when present, with the other language referenced below each field. Label renames use the active language and can be scoped to an object.
- Chinese edits track `needs_en_sync` and `en_sync_fields`. Edit the corresponding English fields to resolve sync, or export the reviewed draft for downstream translation.
- Promote a deferred observation, annotate an unknown gap, or create an action at the playhead.
- Undo up to 48 edits. Reopen the same draft in the same browser to restore its local changes.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Play or pause |
| Comma / period | Step backward / forward one frame |
| Left / right arrow | Seek backward / forward one second |
| L | Toggle selected interval loop |
| A / R / U | Approve / reject / mark pending |
| J / K / N | Previous / next / next pending |
| [ / ] | Set start / end at the playhead |
| C | Create an action |
| Ctrl+Z / Cmd+Z | Undo |
| Ctrl+K / Cmd+K | Open the command palette |
| ? | Show keyboard shortcuts |

Form controls retain their normal typing and editing shortcuts.

## Exports

| Download | Contents |
| --- | --- |
| Reviewed Draft JSON | Complete machine-draft envelope, reviewed actions, rejection audit, and rebuilt catalog. Generic inputs produce a reviewed array with canonical timing/labels and review notes. Both preserve bilingual fields and pending sync flags. |
| Clean JSON | Canonical English player records with timing, label, atomic action and tool when used, boxes, and relations. |
| Clean CSV | 14-column English UTF-8 interval table with action, tool, review metadata, and quoted multiline descriptions. |

Both clean formats support approved actions alone or approved actions plus pending observed actions. A clean export is blocked if any included action needs English synchronization. Download the reviewed draft or resolve the indicated English fields first. Bilingual `*_zh` fields and sync metadata are review-stage extensions in `.reviewed.json`. The `.clean.json` and `.clean.csv` downloads use the canonical English dataset schema.

## Repository files

| File | Purpose |
| --- | --- |
| [action_reviewer.html](action_reviewer.html) | Standalone browser workbench |
| [example_machine_draft.json](example_machine_draft.json) | Bilingual assembly example |
| [USAGE.md](USAGE.md) | Workflow, input conventions, local storage, and output schemas |
| [README.md](README.md) | Overview and quick start |
| [.gitignore](.gitignore) | Local file exclusions |
