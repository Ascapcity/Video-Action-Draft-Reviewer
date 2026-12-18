# Review workflow and schema guide

## Load a draft

Open `action_reviewer.html` directly in a modern desktop browser. Choose the video and draft in either order, or drop both files anywhere on the page. The browser decodes the video locally. Opening a draft alone enables annotation editing and seeking on the timeline without a video image.

Choose **Try Live Demo** or open `action_reviewer.html?demo=1` to load the built-in 16-second, 30 fps assembly sequence. Play, step frames, edit intervals, and export as with local footage. **Replace video** and **Replace draft** open local files from the media strip. The sun/moon button remembers the studio theme for the next session.

**Machine drafts.** The reviewer recognizes a root `schema_version` beginning with `machine-draft`, or a root `actions` array with `video` metadata. It retains the original envelope, including scan coverage, run metadata, limitations, failed stages, normalization history, and timeline segments. It reads `video.path` or `video.source_path` as the source media and `video.source_frame_rate` as the frame rate. Reviewed drafts can be reopened, including their rejection audit.

**Generic JSON.** Supply an array of records, a single record, or a wrapper with a `records`, `annotations`, `actions`, or `data` array. Canonical player records can contain `id`, `source_media`, `time`, `labels`, `boxes`, and `relations`. Flat records can supply `action_id`, `label`, `action`, `object`, `tool`, `description`, and `reviewer_note`. The `label` is the full action phrase (e.g. "Insert cable"), `action` is the atomic verb (e.g. "insert"), and `tool` names the operating instrument or is `null` for bare-hand work. Canonical player labels may carry the verb in `labels.verb` and the instrument in `labels.tool`. A legacy record with only `action` and no explicit label or verb still uses that value as the full label. Missing action IDs are generated. Duplicate IDs receive a numeric suffix. With mixed source files, a loaded video's basename selects matching records case-insensitively, including Windows paths. The timeline caption indicates when the queue is showing all records because no name matched.

**JSONL, CSV, and TSV.** Use one JSON object per nonempty JSONL line. Tables use a header and UTF-8 text. Quote fields containing delimiters, quotes, or line breaks, and double quotes inside quoted fields. The table reader also accepts a UTF-8 byte-order mark. JSON-encoded boxes and relations can be supplied in table cells.

| Time representation | Accepted fields |
| --- | --- |
| Seconds | `start_s/end_s`, `start_sec/end_sec`, `source_start_s/source_end_s`, `start/end`, `onset/offset` |
| Single timestamp | `timestamp_s`, `timestamp_sec`, or `timestamp` |
| Frames | `start_frame/end_frame`, `frame_start/frame_end`, `frame_index`, or `frame` |
| Frame rate | `source_fps`, `fps`, `frame_rate`, or machine-draft video metadata |

Time fields can be flat or nested in `time`. Frame indices are zero-based. End frames are exclusive unless `end_convention` is `inclusive`. A single timestamp or frame creates a one-frame interval. Frame calculations use 30 fps when no positive rate is available. The first time field in use must provide a numeric start, timestamp, or frame.

```csv
action_id,source_media,start_s,end_s,label,object,status
A01,bench.mp4,2.5,3.75,Seat board,Controller board,observed
A02,bench.mp4,4,4.5,Check latch,Connector latch,uncertain
```

## Verify action intervals

Click a timeline bar or queue row to select and seek. Overlapping intervals occupy separate lanes. Bars are at least six pixels wide. Choose **Fit**, **2x**, **4x**, **8x**, or **16x** to zoom around the playhead. Hold Ctrl or Cmd and scroll to zoom around the pointer. Drag the ruler to scrub. **Auto-follow** keeps the playhead visible during playback. Hatched bands show failed scan windows. The overlay shows active records, review-state badges, and available spatial annotations. Clear **Hide rejected on overlay** to inspect rejected records. The search, decision, confidence, and EN sync filters control the queue and interval bars. The monitor still displays concurrent actions for the loaded media.

Drag a handle on the selected interval to trim it. The readout shows the new boundary while dragging, and Undo restores the whole gesture. Use **Loop selected** to replay a short interval. Use the scrubber or evidence chips to position the playhead, then press **[** or **]** to set a boundary. Type seconds directly or nudge by one source frame or half a second. Each edit marks `boundary_status` as `human_refined`. The editor keeps both endpoints ordered and within the available media duration. For variable-frame-rate media the frame controls move by a nominal frame duration.

**Approve** sets `review_status` to `approved`, clears `review_required`, and sets confidence to `observed`. **Reject** clears the review requirement and keeps the record for audit. **Pending** restores the review requirement. Auto-advance searches forward through the filtered queue for a pending action and wraps at the end. The top progress meter counts decisions across the entire draft.

Press **Ctrl+K** or **Cmd+K** to search commands and jump to actions by either language’s action label, atomic action, object, tool, description, reviewer note, ID, or timestamp. Use the arrow keys and Enter to run a result. Escape closes the palette. Press **?** to see the shortcut list.

## Normalize labels and recover missed actions

The action inspector suggests labels, atomic actions, objects, and operating tools from the original catalog and current actions, with frequent values first. Edit these structured fields, confidence, evidence description, or reviewer note directly. Leave the operating tool input blank for `null` (bare hand). For a batch edit, expand **Merge / Rename Label Across All...**, enter the exact current and replacement labels, and optionally enter an exact object. The replacement uses the active display language and covers the whole draft, including filtered-out records. Undo reverses the batch in one step.

- **Deferred Observations** shows single-frame candidates and their reasons. **Promote to Action** starts an interval at the first evidence time, up to one second long. The action carries its structured fields, bilingual translations, any pending sync flags, and evidence. It starts pending with human-refined boundaries. The observation disappears from the active deferred list.
- **Timeline Segments** shows the original coverage assessment. **+ Create Action in Gap** starts a new interval spanning the selected unknown segment. The coverage snapshot remains available as provenance.
- **+ New Action** creates a pending interval at the playhead, up to 1.5 seconds long, and focuses the label. At the end of the media, creation moves the start back enough to leave a valid interval.
- **Delete Action** removes the record from the reviewed dataset. Use **Reject** when you want a rejection audit entry. **Undo** restores deletions and promotions as well as decisions, boundary edits, and renames.

## Bilingual review and English sync

A single draft file may embed `label_zh`, `action_zh`, `object_zh`, `tool_zh`, and `description_zh` alongside the original English fields. When any Chinese field is present, the workspace opens in **中文** mode. Use the header's **中文 / EN** switch (also available in the command palette) to change the displayed language instantly. The inspector shows the other language as a muted reference beneath each of the five fields. A missing Chinese field displays its English counterpart. An explicit `tool_zh: null` displays a blank tool input for bare-hand work.

Editing a Chinese value marks the corresponding base field in `en_sync_fields` and sets `needs_en_sync` to true. Reverting to its last synced Chinese value removes that field from the list. Enter **EN** mode and edit each indicated English field to mark it synchronized. The **Edit EN** button focuses the first pending field. English edits establish the current Chinese value as the new sync baseline. Boundary edits, decisions, confidence and reviewer notes leave the sync flags intact. A draft reopened with pending sync keeps those fields pending until they are resolved in EN mode.

Use the queue’s **Needs EN sync** filter to find pending records. Search always includes both languages. New actions created in Chinese mode start with empty English fields, and edited Chinese fields are marked for sync. Export the reviewed draft to pass pending translations downstream, or resolve the English changes in the reviewer before exporting a clean dataset.

## Save and restore

After an edit, the badge changes from **Saving…** to **Saved locally** when browser storage succeeds. The storage key includes the draft filename, its content signature, and its video hash when present. Reopen the same input from the same app location and browser profile to restore the review. Renaming or changing the source file starts a separate review.

The auto-save stores changed fields keyed by action ID, added records, deleted IDs, and promoted observation indices. Promoted evidence is referenced from the source draft. Undo uses up to 48 in-memory snapshots and starts fresh on reload. **Reset All Edits** asks for confirmation and restores the loaded file. If storage fills up or the browser disables it, the badge reports the failure and editing continues in memory. Download a reviewed draft before closing in that case. Browser storage quotas vary, and arbitrarily large edits can exceed them.

## Export schemas

All three downloads operate on the entire input, independent of active search, media matching, and queue filters. The clean selector includes either approved actions alone, or approved actions plus pending actions with observed confidence. Both clean formats exclude rejected actions. If any action included by the selector has `needs_en_sync: true` or a nonempty `en_sync_fields`, the clean download is blocked and identifies the outstanding actions. Reviewed Draft remains available regardless of sync state. The bilingual `*_zh` fields and sync flags are review-stage extensions in `.reviewed.json`. The clean formats are canonical English dataset exports.

### Export Reviewed Draft (.json)

The download uses the suffix `.reviewed.json`. For machine drafts, original root fields are copied and these fields are written:

| Field | Output |
| --- | --- |
| `status` | `human_reviewed` when no actions remain pending, otherwise `in_review` |
| `review_status` | `completed` or `in_progress` under the same condition |
| `reviewed_at` | UTC ISO 8601 timestamp |
| `review_queue_count` | Count of pending actions |
| `actions` | All non-rejected actions, in source or creation order |
| `rejected_actions` | Rejected records, including previously imported rejections |
| `action_catalog` | One entry per exact non-rejected (label, action, object, tool) tuple; pending Chinese-only actions use their Chinese tuple |
| `deferred_observations` | Original observations minus promoted entries |

Each action includes `action_id`, `start_s`, `end_s`, `label`, `action` when used, `object`, `tool` when used (`null` for bare hand), `description`, `status`, `boundary_status`, `review_status`, `review_required`, and `reviewer_note`, plus media, frame rate, boxes, relations, and original fields such as evidence and window IDs. Non-rejected actions receive a deterministic `label_id` in first-occurrence order, starting at `LABEL_0001`. Rejected records retain their historical label ID if present. Catalog entries carry `label_id`, `label`, `action` and `tool` when used, `object`, `status`, and `review_status`. A Chinese field is included in a catalog entry only if all its members supply the same value. Individual translations remain on the actions. A pending member makes its catalog entry pending. Original metadata for the same catalog tuple is retained. Historical timeline and normalization structures describe the original scan.

Reviewed records also preserve present Chinese fields and, for bilingual drafts or drafts carrying sync metadata, `needs_en_sync` (boolean) and `en_sync_fields` (sorted array of base-field names). Generic inputs produce an array of reviewed records with canonical player timing and labels, structured review fields including `review_required` and `reviewer_note`, bilingual fields, and sync metadata. The reviewed array includes all decisions.

### Export Clean JSON (.clean.json)

Each array element follows the canonical Unified Player format. Structured `action` and `tool` are included when used by the draft; bare-hand tools are `null` and omitted from nested `labels.tool`. `timestamp_sec` is the start of the exported interval. Boxes and relations carry their source data. Box coordinates use source-video pixels in the overlay, and relations connect box IDs.

```json
{
  "id": "ACTION_0001",
  "source_media": "bench_assembly.mp4",
  "timestamp_sec": 0,
  "time": {"start_sec": 0, "end_sec": 2.5, "source_fps": 30},
  "labels": {"action": "Pick up board", "verb": "pick up", "noun": "Controller board", "tool": "Precision gripper", "narration": "The gripper lifts the board clear of the tray."},
  "label": "Pick up board",
  "action": "pick up",
  "object": "Controller board",
  "tool": "Precision gripper",
  "status": "observed",
  "review_status": "approved",
  "boundary_status": "human_refined",
  "boxes": [],
  "relations": []
}
```

### Export Clean CSV (.clean.csv)

The UTF-8 table uses RFC 4180 escaping with comma separators, double-quoted special fields, doubled embedded quotes, and CRLF record endings. The 14-column header is present even when no actions qualify. A bare-hand tool is an empty quoted CSV cell (`""`). Times are seconds and `duration_s` is the interval length rounded to milliseconds.

```text
action_id,source_media,start_s,end_s,duration_s,label,action,object,tool,status,review_status,boundary_status,reviewer_note,description
```
