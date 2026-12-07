# Video Action Draft Reviewer

Review temporal action annotations against local video. Open the single HTML file in a desktop browser to inspect evidence, refine intervals, consolidate labels, and export a reviewed draft or a training dataset. Video and annotations stay on your computer. The workbench needs no installation, server, or internet connection.

## Quick start

1. Open [action_reviewer.html](action_reviewer.html).
2. Choose **Try Live Demo** to review a 16-second animated electronic assembly. To try importing a file, select **Open draft** and choose [example_machine_draft.json](example_machine_draft.json) to explore seven assembly actions, two deferred observations, and an unscanned window. The sample works without video.
3. For your own footage, drop a local video and its annotation file onto the page. Click an interval, turn on **Loop selected**, and adjust the boundaries while watching the evidence.
4. Choose **Approve** or **Reject** to advance to the next pending action. Download **Export Reviewed Draft** to keep a portable copy of the review.

## Review tools

- Zoom the timeline up to 16x, scrub its ruler, or drag either edge of the selected interval. Undo reverses an entire trim gesture.
- Use the command palette to find an action by label, object, ID, or timestamp. The sun/moon button switches between Cinema Dark and Daylight Studio.
- Colored intervals distinguish approved, rejected, observed, and uncertain actions. Hatched windows show failed scans.
- Search the queue or filter by decision and confidence. Inspect evidence timestamps, warnings, and merge notes.
- Change a single label or rename it across the draft, optionally scoped to an object.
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
| Reviewed Draft JSON | Complete machine-draft envelope, reviewed actions, rejection audit, and rebuilt catalog. Generic inputs produce a canonical array with review notes. |
| Clean JSON | Player-compatible records with timing, labels, boxes, and relations. |
| Clean CSV | UTF-8 interval table with review metadata and quoted multiline descriptions. |

Both clean formats support approved actions alone or approved actions plus pending observed actions.

## Repository files

| File | Purpose |
| --- | --- |
| [action_reviewer.html](action_reviewer.html) | Standalone browser workbench |
| [example_machine_draft.json](example_machine_draft.json) | English assembly example |
| [USAGE.md](USAGE.md) | Workflow, input conventions, local storage, and output schemas |
| [README.md](README.md) | Overview and quick start |
| [.gitignore](.gitignore) | Local file exclusions |
